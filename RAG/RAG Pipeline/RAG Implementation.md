---
tags:
  - ai
  - llm
  - rag
aliases:
  - RAG Implementation
  - Triển khai RAG bằng code
up: "[[RAG Pipeline]]"
---

# RAG Implementation (Triển khai bằng code)

Hiện thực hóa [[RAG Pipeline]] bằng code từng bước. Phạm vi chính: chunking → embedding → lưu vector → **similarity search**; sau đó mới nối sang gọi Claude sinh câu trả lời.

## Lộ trình 5 bước

| Bước | Việc làm | Ghi nhớ | Chạy khi nào |
| --- | --- | --- | --- |
| 1. **Chunk the text by section** | Tách tài liệu theo từng mục | Dùng [[Structure-Based Chunking]], mỗi chunk trọn một chủ đề / ý chính | Trước |
| 2. **Generate embeddings for each chunk** | Embed từng chunk | vd. `voyage-3-large`, `input_type="document"` ([[VoyageAI]]) | Trước |
| 3. **Create a vector store and add each embedding** | Khởi tạo kho, nạp vector kèm chunk gốc / metadata | [[Vector Database]] | Trước |
| 4. **Embed the user's question** | Embed câu hỏi | **Cùng model**, `input_type="query"` | Mỗi câu hỏi |
| 5. **Search the store** | So vector câu hỏi với vector đã lưu, lấy top chunk | [[Cosine Similarity\|Cosine similarity / distance]] | Mỗi câu hỏi |

**Chưa gồm Generation:** so với 6 bước trong [[RAG Pipeline]], còn bước ghép top chunk vào prompt và gọi Claude.

## Code từng bước

### Bước 1: Chunk văn bản

Đọc file Markdown và tách theo section. Hàm `chunk_by_section` (tách tại heading `##`) phải được định nghĩa trước, xem code ở [[Structure-Based Chunking]].

```python
with open("./report.md", "r", encoding="utf-8") as f:
    text = f.read()

chunks = chunk_by_section(text)

chunks[2]  # Test to see the table of contents
```

- `with` tự đóng file; `f.read()` đọc toàn bộ thành **một chuỗi**.
- Nên truyền `encoding="utf-8"`: encoding mặc định có thể khác (nhất là trên **Windows**) → lỗi đọc hoặc sai ký tự có dấu.
- `chunks[2]` là phần tử **thứ 3** (index từ `0`); với tài liệu ví dụ, đó là **mục lục**.
- Dòng `chunks[2]` chỉ tự hiển thị trong **notebook / REPL**; chạy script thì dùng `print(chunks[2])`.

**Xem thử chunk trước khi embed** (Bước 2):

- **Ranh giới cắt** có đúng theo tiêu đề không, hay tách gãy nội dung.
- Có **chunk nhiễu** hoặc **quá dài / quá ngắn** không. Vd. mục lục nhiều tên mục nhưng ít nội dung → quyết định giữ, gộp hay lọc bỏ.

### Bước 2: Tạo embedding cho chunk

Embed cả danh sách `chunks` trong **một lời gọi** (*batch*). `generate_embedding` được cập nhật để nhận cả **`str`** lẫn **`list[str]`** (bản đầu chỉ nhận một chuỗi, xem [[VoyageAI]] — cả phần thiết lập `client`):

```python
def generate_embedding(text, model="voyage-3-large", input_type="query"):
    is_list = isinstance(text, list)
    texts = text if is_list else [text]
    result = client.embed(texts, model=model, input_type=input_type)
    return result.embeddings if is_list else result.embeddings[0]

embeddings = generate_embedding(chunks, input_type="document")
```

- Đầu vào `list` → trả về list vector, **cùng thứ tự 1-1** với `chunks`; đầu vào `str` → trả về một vector.
- Hàm **mặc định `"query"`** → khi embed chunk phải truyền `input_type="document"`; chỉ gọi `generate_embedding(chunks)` thì chunk bị embed như câu hỏi mà **không báo lỗi**.
- Batch **ít lời gọi API hơn, nhanh hơn** so với gửi từng chunk.

**Khi vận hành thực tế:**

- **Loại chunk rỗng** trước khi embed. Lọc ngay trên `chunks` (`chunks = [c for c in chunks if c.strip()]`) để list chunk và list vector không lệch nhau; sau khi lọc, index có thể thay đổi.
- Tài liệu lớn → **chia nhiều batch**, tránh vượt giới hạn số chuỗi, token hoặc payload của API.

### Bước 3: Lưu vào vector store

Khởi tạo kho, nạp từng vector kèm **văn bản gốc** tương ứng.

```python
store = VectorIndex()

assert len(embeddings) == len(chunks)
for embedding, chunk in zip(embeddings, chunks):
    store.add_vector(embedding, {"content": chunk})
```

- `VectorIndex` **không phải thư viện chuẩn của Python** — là lớp kho vector tự viết (hoặc bọc một vector database); phải định nghĩa / import trước.
- `zip` ghép vector (Bước 2) với chunk (Bước 1) **theo thứ tự** → không được xáo trộn một trong hai list.
- `zip` **âm thầm bỏ phần dư** khi hai list lệch độ dài → kiểm tra `len` trước (Python 3.10+ có thể dùng `zip(..., strict=True)`). Kiểm tra độ dài **không phát hiện** được sai thứ tự.
- `add_vector` đưa vector vào chỉ mục, kèm **metadata** chứa văn bản gốc ở khóa `"content"`.

**Vì sao phải lưu cả văn bản gốc:**

- Từ vector **không khôi phục trực tiếp** được văn bản gốc, mà prompt cho Claude cần **text thật**. Có thể lưu trực tiếp text hoặc chỉ lưu tham chiếu, xem [[Vector Database#Gắn vector với văn bản gốc]].
- Dùng dict metadata → dễ **thêm thông tin** sau này (tên file, tiêu đề section, số trang, mã tài liệu) mà không đổi cấu trúc lưu trữ.

**Production:** kho minh họa này thường được thay bằng (hoặc kết nối tới) [[Vector Database]] chuyên dụng, có **lưu bền vững** (*persistence*) và đánh chỉ mục nhanh.

### Bước 4: Embed câu hỏi của người dùng

Truyền **một chuỗi** vào cùng hàm ở Bước 2.

```python
user_embedding = generate_embedding(
    "What did the software engineering dept do last year?",
    input_type="query",
)
```

- Đầu vào là `str` → `user_embedding` là **một vector** (không phải list vector), **cùng không gian** với vector tài liệu trong `store`.
- `input_type="query"` giúp model tối ưu vector câu hỏi để tìm tài liệu liên quan (lúc lưu chunk dùng `"document"`). Đây cũng là mặc định của hàm, nhưng **ghi rõ** để tránh nhầm.
- Tiếp theo: dùng `user_embedding` để **similarity search** trên `store`.

### Bước 5: Tìm nội dung liên quan

```python
results = store.search(user_embedding, 2)

for doc, distance in results:
    print(distance, "\n", doc["content"][0:200], "\n")
```

- Tham số `2` là **top-k = 2** → lấy 2 chunk gần nhất.
- `results` là list cặp `(doc, distance)`, xếp từ **gần nhất đến xa dần**; `doc` là metadata đã lưu ở Bước 3.
- `distance` là **cosine distance** = `1 − cosine similarity` (từ `0` đến `2`) → **càng nhỏ càng liên quan**. Tài liệu gốc có thể gọi là *similarity scores*, đừng đọc ngược chiều (xem [[Cosine Similarity]]).
- `doc["content"][0:200]` chỉ in **200 ký tự đầu** để xem nhanh.

**Kết quả với tài liệu mẫu:**

| Hạng | Chunk | Cosine distance | Similarity tương ứng |
| --- | --- | --- | --- |
| 1 | **Section 2: Software Engineering** | `0.71` | `0.29` |
| 2 | **Methodology** | `0.72` | `0.28` |

- Hạng 1 đúng chủ đề được hỏi.
- **Chênh lệch rất sát (`0.01`)** → không nên chỉ tin vào một chunk; thứ hạng có thể đổi khi thay đổi cách chunk, câu hỏi hoặc model. Lấy **top-k** (vd. 2–3).
- `0.71` **không tự nó cho biết là khớp kém**: thang điểm **tùy model**, nên đánh giá theo thứ hạng và kiểm thử trên nhiều câu hỏi.
- Với điểm sát như trên, **ngưỡng distance** khó tách hai chunk. Muốn lọc chunk gây loãng ngữ cảnh: đọc nội dung chunk để kiểm tra, cân nhắc **rerank** ([[Retrieval]]) hoặc chỉ dẫn trong prompt để Claude bỏ qua phần không liên quan.

**Hết khâu Retrieval.** Trước khi gọi Claude:

- Đưa **nội dung đầy đủ** của chunk vào prompt, **không** dùng bản cắt `[0:200]`.
- **Top-k** vẫn có thể trả về chunk kém liên quan → cân nhắc thêm **ngưỡng distance** (giữ chunk có distance **dưới** ngưỡng), chỉnh theo dữ liệu và model.
- Ghép chunk + câu hỏi gốc vào prompt, xem bước 6 trong [[RAG Pipeline]].

## Điểm cần kiểm tra trong code

**Nhất quán giữa lúc lưu và lúc tìm:**

- **Embedding model** — giống nhau ở cả hai phía.
- **`input_type`** — khác nhau có chủ đích: `"document"` khi lưu, `"query"` khi tìm.
- **Chuẩn hóa và độ đo** — khớp với cấu hình của vector store.
- **Chiều xếp hạng** — **similarity** càng **cao** càng gần; **distance** càng **thấp** càng gần. Sắp xếp ngược sẽ lấy ra chunk kém liên quan nhất.

**Liên kết vector ↔ văn bản gốc:** mỗi vector phải gắn đúng **chunk text** (và metadata) của nó, vì thứ đưa vào prompt là **văn bản**, không phải vector. Khi embed theo batch, vector trả về **cùng thứ tự** với danh sách chunk → ghép cặp theo thứ tự đó.

## Liên kết

- Thuộc: [[RAG Pipeline]]
- Code chia chunk: [[Size-Based Chunking]], [[Sentence-Based Chunking]]
- Code tạo embedding: [[VoyageAI]]
