---
tags:
  - ai
  - llm
  - rag
aliases:
  - Hybrid Search
  - Tìm kiếm kết hợp
up: "[[Retrieval]]"
---

# Hybrid Search (Semantic + BM25)

**Hybrid search** chạy **song song** [[Semantic Search]] (vector) và [[BM25]] (lexical) trên cùng tập chunk, rồi **gộp thứ hạng** → tận dụng điểm mạnh của cả hai. Phù hợp với hầu hết bài toán RAG thực tế.

**Nguyên lý bổ trợ:** hai cơ chế bù **điểm mù** của nhau — semantic bắt câu hỏi theo **ý tưởng / diễn đạt lại**; BM25 bắt **đúng chuỗi ký tự** mà embedding dễ làm loãng → xử lý ổn định cả câu hỏi khái niệm lẫn tra cứu chính xác.

## Luồng xử lý

```mermaid
graph LR
    Q["Câu hỏi"] --> V["Vector search"]
    Q --> B["BM25"]
    V --> F["Gộp thứ hạng<br/>(vd. RRF)"]
    B --> F
    F --> R["Rerank<br/>(tùy chọn)"]
    R --> T["Top chunk → LLM"]
```

1. **Chạy song song 2 nhánh** — semantic (bắt đồng nghĩa, diễn đạt khác) + lexical/BM25 (bắt từ khóa, mã lỗi, ID, tên riêng).
2. **Gộp kết quả (rank fusion)** — vấn đề: **thang điểm lệch nhau** (cosine bị chặn trong khoảng cố định; BM25 **không có giới hạn trên**) → không cộng thẳng điểm thô được.
3. **Lấy top-k → LLM**, có thể chèn **Cross-encoder Rerank** trước đó để lọc nhiễu tinh hơn.

| Cách gộp | Cơ chế | Khi nào dùng |
| --- | --- | --- |
| **RRF** (*Reciprocal Rank Fusion*) | Dựa trên **thứ hạng** ở từng danh sách, không dùng điểm thô → ít nhạy với lệch thang điểm | Mặc định, không cần tinh chỉnh |
| **Weighted Sum** | **Chuẩn hóa** điểm rồi cộng theo trọng số (vd. `0.5 × semantic + 0.5 × lexical`) | Muốn ưu tiên một phía theo loại câu hỏi |

## Chi tiết

```mermaid
graph TD
    H["Hybrid Search"] --> RRF["Reciprocal Rank Fusion"]
    H --> MR["Multi-Index Retriever"]
```

- [[Reciprocal Rank Fusion]] — công thức RRF, hằng số `k`, lưu ý lấy dư ứng viên mỗi nhánh.
- [[Multi-Index Retriever]] — lớp `Retriever` điều phối `VectorIndex` + `BM25Index` qua giao diện chung `add_document` / `search`.

## Lợi ích

- **Tăng cả recall lẫn precision** — không bỏ sót đoạn đúng nghĩa nhưng khác từ, vẫn bắt trúng mã định danh chính xác.
- **Chống nhiễu** — đoạn chỉ "na ná" chủ đề nhưng thiếu từ khóa bắt buộc bị kéo xuống hạng.

## Ví dụ: tìm mã sự cố INC-2023-Q4-011

**Semantic search đơn lẻ → false positive:** chuỗi chứa `2023`, `Q4` — token hay gặp trong báo cáo tài chính → vector câu hỏi mang sắc thái *"báo cáo quý 4/2023"* → chunk **Financial Analysis** bị xếp hạng cao do **conceptual similarity**, dù **không hề chứa** mã sự cố.

**Hậu quả trong RAG:**

- **Lãng phí context window** — nhồi nhiễu (noise) vào prompt.
- **Hallucination** — LLM có thể bịa mối liên hệ giữa sự cố an ninh và tài chính Q4 chỉ vì hai đoạn cùng nằm trong ngữ cảnh.
- **Trải nghiệm tra cứu kém** — tìm ticket cụ thể nhưng nhận bài phân tích chung chung.

**Cách xử lý:**

1. **[[BM25]] / sparse search** — coi `INC-2023-Q4-011` là token cứng, chỉ chấm điểm cao cho chunk chứa **đúng chuỗi** đó.
2. **Hybrid + RRF** — vector xếp *Cybersecurity* #1, *Financial* #2; BM25 xếp *Cybersecurity* #1, *Financial* không có điểm. Với RRF (`k = 60`): *Cybersecurity* ≈ `1/61 + 1/61 ≈ 0.033`, *Financial* ≈ `1/62 ≈ 0.016` → *Cybersecurity* vững vị trí đầu, *Financial* tụt hạng (bị loại nếu nằm ngoài top-k).
3. **Metadata filtering** — nếu mã được trích thành metadata (vd. `incident_id: "INC-2023-Q4-011"`) → **lọc trước** rồi mới vector search.

**Kết quả test thực tế** — query `"what happened with INC-2023-Q4-011?"` qua [[Multi-Index Retriever]]:

| Hạng | Vector-only | Hybrid (Vector + BM25 + RRF) |
| --- | --- | --- |
| **1** | Section 10 — Cybersecurity (đúng) | Section 10 — Cybersecurity, Incident Response Report |
| **2** | Section 3 — Financial Analysis (**nhiễu** do `2023` / `Q4`) | Section 2 — Software Engineering, Project Phoenix Stability |
| **3** | … | Section 5 — Legal Developments |

- **Section 10 giữ #1** — khớp cả ngữ nghĩa (vector) lẫn đúng mã (BM25) → RRF cao nhất.
- **Financial Analysis bị đẩy khỏi top** — chỉ na ná về thời điểm, thiếu từ khóa → BM25 không nâng đỡ, bị chunk liên quan hơn vượt qua.
- **Bài học:** không phương pháp đơn lẻ nào hoàn hảo; hybrid là **lớp bảo vệ kép** — chunk muốn lên top phải thuyết phục **cả hai góc nhìn** (đúng ý nghĩa + đúng thuật ngữ) → context cho LLM sạch hơn.

## So sánh

| Tiêu chí | Semantic (Vector) | BM25 (Lexical) | Hybrid |
| --- | --- | --- | --- |
| **Cách khớp** | Ngữ nghĩa, khái niệm | Từ khóa, chuỗi ký tự | Cả hai |
| **Diễn đạt khác từ** | Rất tốt | Kém | Rất tốt |
| **Mã lỗi, ID, tên riêng** | Dễ lệch / bỏ sót | Rất chính xác | Rất chính xác |
| **Phù hợp** | Câu hỏi mở, khái niệm | Tra cứu chính xác, kỹ thuật | Hầu hết bài toán thực tế |

**Đánh đổi:**

- Duy trì **2 chỉ mục** song song: vector index + **inverted index** (cho BM25) → tốn thêm lưu trữ, tính toán, độ trễ.
- Thêm bước gộp, có thể thêm reranker → hệ thống phức tạp hơn.
- Phải **cân chỉnh trọng số** (nếu dùng weighted sum) cho từng tập dữ liệu.

## Liên kết

- Thuộc: [[Retrieval]]
- Thành phần: [[Semantic Search]], [[BM25]]
- Chi tiết: [[Reciprocal Rank Fusion]], [[Multi-Index Retriever]]
- Luồng RAG tổng thể: [[RAG Pipeline]]
