---
tags:
  - ai
  - llm
  - rag
aliases:
  - RAG Pipeline
  - Luồng RAG end-to-end
up: "[[RAG]]"
---

# RAG Pipeline (Luồng end-to-end)

Cách các thành phần của [[RAG]] ghép lại thành luồng khép kín, từ tài liệu thô đến câu trả lời. Pipeline gồm **hai nửa**; bản dưới đây dùng [[Semantic Search]] để truy xuất.

- **Indexing** *(chuẩn bị dữ liệu)* — đọc tài liệu → chia chunk → embed → lưu vào vector index.
- **Query** *(mỗi khi có câu hỏi)* — embed câu hỏi → tìm chunk liên quan → ghép prompt → Claude trả lời.

```mermaid
flowchart TD
    subgraph IDX["Indexing"]
        direction TB
        D["Tài liệu"] --> C["1. Chunking"]
        C --> DE["2. Embed chunk"]
        DE --> I["3. Lưu vào vector database"]
    end
    subgraph QRY["Query"]
        direction TB
        Q["Câu hỏi"] --> QE["4. Embed câu hỏi"]
        QE --> R["5. Retrieval (top-k)"]
        R --> P["6. Prompt: câu hỏi + chunk"]
        P --> A["Claude trả lời"]
    end
    I --> R
```

## Các bước cốt lõi

| Bước | Việc làm | Ghi nhớ |
| --- | --- | --- |
| 1. **Chunking** | Tách tài liệu thành đoạn | Theo chiến lược đã chọn, xem [[Chunking]] |
| 2. **Document embedding** | Chuyển từng chunk thành vector | Thường `input_type="document"` |
| 3. **Lưu trữ** | Lưu vector kèm chunk gốc / metadata | Xem [[Vector Database]] |
| 4. **Query embedding** | Chuyển câu hỏi thành vector | Thường `input_type="query"`, **cùng embedding model** với bước 2 |
| 5. **Retrieval** | So độ tương đồng giữa vector câu hỏi và vector chunk | Lấy **top-k** chunk liên quan nhất |
| 6. **Augmented generation** | Đưa chunk + câu hỏi vào prompt, gửi cho Claude | Câu trả lời bám sát tài liệu |

`input_type` là tham số của embedding API, xem [[VoyageAI]].

## Ví dụ từng bước

### Bước 1: Chunk tài liệu nguồn

Hai đoạn ngắn thuộc hai lĩnh vực, mỗi đoạn là một chunk:

| Chunk | Nội dung | Từ dễ gây nhầm |
| --- | --- | --- |
| **Section 1** — *Medical Research* | *"This year saw significant strides in our understanding of XDR-47, a 'bug' we have not seen before."* | **bug** = mầm bệnh, nghe như lỗi phần mềm |
| **Section 2** — *Software Engineering* | *"This division dedicated significant effort to studying various infection vectors in our distributed systems"* | **infection vectors** = con đường lây nhiễm vào hệ thống (vd. mã độc), nghe như y khoa |

**Ý đồ:** từ vựng của mỗi đoạn gợi đến lĩnh vực của đoạn kia → thử thách việc tìm kiếm nếu chỉ khớp từ khóa (cùng bài toán từ đa nghĩa ở [[Chunking]]). Bước tiếp theo embed từng chunk để so khớp theo **ngữ nghĩa**.

### Bước 2: Tạo embedding cho chunk

Giả lập một embedding model **"hoàn hảo" chỉ có 2 chiều**: index 0 = mức liên quan **y khoa**, index 1 = mức liên quan **kỹ thuật phần mềm**.

> Chỉ để minh họa: model thật (vd. `voyage-3-large`) tạo vector **nhiều chiều hơn rất nhiều** và các chiều **không có nhãn cố định** (xem [[Text Embeddings]]).

| Chunk | Vector `[y khoa, phần mềm]` | Vì sao |
| --- | --- | --- |
| **Section 1** — *Medical Research* | `[0.97, 0.34]` | Chủ yếu là y khoa (nghiên cứu mầm bệnh XDR-47); hơi nghiêng sang phần mềm do từ **bug** |
| **Section 2** — *Software Engineering* | `[0.30, 0.97]` | Chủ yếu là phần mềm (**distributed systems**); hơi nghiêng sang y khoa do **infection vectors** |

- Từ đa nghĩa / chéo lĩnh vực làm vector **lệch nhẹ** sang chiều còn lại, nhưng chiều chủ đạo vẫn rõ.
- Mỗi chunk thành một **điểm trên mặt phẳng** → so khớp theo vị trí trong không gian vector thay vì từng chữ. Câu hỏi cũng sẽ được embed theo cùng cách để đo xem gần chunk nào hơn.

#### Chuẩn hóa vector (Normalization)

Co giãn mỗi vector về độ dài (**L2 norm**) = **1.0**, **giữ nguyên hướng**: chia từng thành phần cho độ dài gốc. Với `v = [x, y]`: `v / √(x² + y²)`.

| Chunk | Vector gốc | Độ dài | Sau chuẩn hóa (xấp xỉ) |
| --- | --- | --- | --- |
| Section 1 | `[0.97, 0.34]` | ≈ 1.0279 | `[0.944, 0.331]` |
| Section 2 | `[0.30, 0.97]` | ≈ 1.0153 | `[0.295, 0.955]` |

- Nhiều embedding API (vd. [[VoyageAI]]) **trả về vector đã chuẩn hóa sẵn**, không cần tính tay. Không phải model nào cũng vậy → kiểm tra tài liệu.
- Mọi vector nằm trên **đường tròn đơn vị** (*unit circle*, 2 chiều) hoặc **mặt cầu đơn vị** (nhiều chiều).
- Độ dài bằng nhau → chỉ còn khác nhau về **hướng / góc**, phản ánh khác biệt ngữ nghĩa.
- **Cosine similarity** khi đó bằng đúng **dot product**, tính gọn hơn.

### Bước 3: Lưu vào vector database

Lưu vector kèm văn bản chunk / metadata vào [[Vector Database]].

Đây là mốc **kết thúc tiền xử lý** (*preprocessing*):

- Bước 1–3 chạy **trước** (*ahead of time*), không lặp lại theo từng câu hỏi — chỉ cần xử lý lại khi tài liệu **thay đổi hoặc thêm mới**.
- Hệ thống **dừng chờ user query**; câu hỏi đến sẽ kích hoạt luồng query (bước 4–6).

### Bước 4: Xử lý câu hỏi của người dùng

Mở đầu luồng **runtime**. Câu hỏi: *"I'm curious about the company. In particular, what did the software engineering dept do this year?"*

Embed câu hỏi bằng **cùng embedding model** đã dùng cho chunk (với `input_type="query"`) → vector nằm **cùng không gian**, so sánh được với vector đã lưu.

| Vector `[y khoa, phần mềm]` | Giá trị | Ghi chú |
| --- | --- | --- |
| Gốc | `[0.1, 0.89]` | Y khoa rất thấp; phần mềm rất cao vì hỏi đích danh **software engineering dept** |
| Sau chuẩn hóa (độ dài ≈ 0.8956) | `[0.112, 0.994]` | Trên đường tròn đơn vị, lệch mạnh về trục phần mềm |

Bước tiếp theo so vector này với vector (đã chuẩn hóa) của hai chunk: Section 1 `[0.944, 0.331]`, Section 2 `[0.295, 0.955]`. Về trực quan, **Section 2** có góc lệch nhỏ hơn hẳn.

### Bước 5: Tìm embedding tương đồng

Gửi vector câu hỏi `[0.112, 0.994]` tới [[Vector Database]] để tìm các vector tương đồng nhất.

| Chunk | Vector | Cosine similarity với câu hỏi (xấp xỉ) | Kết quả |
| --- | --- | --- | --- |
| Section 1 — *Medical Research* | `[0.944, 0.331]` | 0.43 | Lệch hẳn sang y khoa, góc lớn |
| **Section 2** — *Software Engineering* | `[0.295, 0.955]` | **0.98** | Cùng nghiêng về phần mềm, góc rất nhỏ → **được chọn** |

- Cách tính (dot product vì đã chuẩn hóa, xem [[Cosine Similarity]]):
  - Section 1: `0.112 × 0.944 + 0.994 × 0.331 ≈ 0.43`
  - Section 2: `0.112 × 0.295 + 0.994 × 0.955 ≈ 0.98`
- Hệ thống thật làm tương tự trên vector hàng trăm / hàng nghìn chiều, trả về **top-k** chunk tốt nhất kèm **văn bản gốc và metadata**.
- Độ đo thường dùng: **cosine similarity**, **dot product** (điểm **càng cao** càng gần) hoặc **Euclidean distance** (khoảng cách **càng nhỏ** càng gần).
- Hoàn tất khâu **Retrieval**. Bước tiếp theo đưa nội dung Section 2 + **câu hỏi gốc** vào prompt gửi cho Claude.

### Bước 6: Tạo prompt cuối và gọi Claude

Ghép **câu hỏi của người dùng** + chunk liên quan nhất (**Section 2**) thành một prompt, gửi cho Claude. Khung prompt:

```text
Answer the user's question using the report below.

<user_question>
{user_question}
</user_question>

<report>
{retrieved_chunks}
</report>
```

| Thành phần | Vai trò |
| --- | --- |
| Chỉ dẫn nhiệm vụ | Nêu nhiệm vụ và nguồn thông tin chính cần bám vào |
| `<user_question>` | Tách câu hỏi khỏi nội dung tài liệu |
| `<report>` | Chứa chunk truy xuất được, **giữ cả tiêu đề mục** làm ngữ cảnh |

→ Claude trả lời dựa trên ngữ cảnh được cung cấp thay vì chỉ dựa vào kiến thức huấn luyện. Pipeline hoàn tất.

**Khi chunk không chứa câu trả lời:** vd. hỏi *"How many bugs did engineers fix this year?"*, trong khi câu trích của Section 2 chỉ nói về việc nghiên cứu **infection vectors**, không có số lỗi đã sửa. Câu trả lời đúng là nêu rõ tài liệu không có số liệu này. Chunk đúng **giúp** giảm bịa đặt nhưng **không bảo đảm**.

**Production** nên bổ sung vào prompt:

- **Cách xử lý khi thiếu thông tin** — yêu cầu nói rõ nếu tài liệu không có dữ liệu.
- **Trích dẫn nguồn / chunk**.
- **Định dạng đầu ra** mong muốn.

## Điểm cần kiểm tra

- **Cách chèn ngữ cảnh vào prompt** — prompt cần giúp Claude **ưu tiên thông tin trong tài liệu** và hạn chế suy diễn ngoài lề.
- **Cách đo độ tương đồng** — xem mục cơ chế trong [[Semantic Search]].
- **Chọn `top-k`** (số chunk lấy ra) — vừa **đủ ý** để trả lời, nhưng không làm **phình prompt**.

## Liên kết

- Triển khai bằng code: [[RAG Implementation]]
- Thuộc: [[RAG]]
- Thành phần: [[Chunking]], [[Retrieval]], [[Text Embeddings]]
- Tạo embedding bằng Python: [[VoyageAI]]
