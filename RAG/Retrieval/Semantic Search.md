---
tags:
  - ai
  - llm
  - rag
aliases:
  - Semantic Search
  - Vector Search
  - Tìm kiếm ngữ nghĩa
up: "[[Retrieval]]"
---

# Semantic Search (Tìm kiếm ngữ nghĩa)

**Semantic search** là phương pháp **phổ biến nhất** để tìm chunk liên quan trong [[RAG]]: biểu diễn cả câu hỏi và từng chunk thành vector số ([[Text Embeddings|text embedding]]), rồi tìm các chunk gần câu hỏi nhất trong không gian vector → khớp theo **ý nghĩa và ngữ cảnh**, kể cả khi không dùng cùng từ ngữ.

## So với keyword search

- **Keyword-based search** — so khớp trực tiếp từ / chuỗi ký tự.
- **Semantic search** — so độ gần nhau về nghĩa.

Ví dụ: hỏi *"What risks does this company face?"*, tài liệu viết *"key business vulnerabilities"* hoặc *"threats to operations"* → khớp từ khóa thuần túy có thể **bỏ sót** dù nghĩa rất sát.

## Cơ chế

1. **Embed tài liệu** *(thường ở bước tiền xử lý)* — mỗi chunk qua **embedding model** → vector, lưu vào **vector index**.
2. **Embed câu hỏi** *(khi truy vấn)* — dùng **cùng embedding model**.
3. **So độ tương đồng** — tính khoảng cách / độ tương đồng (vd. **cosine similarity** hoặc **dot product** — với vector đã chuẩn hóa độ dài 1, hai cách cho cùng kết quả), lấy **top chunk** điểm cao nhất đưa vào prompt.

```mermaid
graph LR
    C["Các chunk"] --> M1["Embedding model"]
    M1 --> I["Vector index"]
    Q["Câu hỏi"] --> M2["Cùng embedding model"]
    M2 --> S["So độ tương đồng"]
    I --> S
    S --> T["Top chunk → prompt"]
```

## Thành phần

```mermaid
flowchart TD
    S["Semantic Search"] --> E["Text Embeddings"]
    S --> V["VoyageAI"]
    S --> D["Vector Database"]
    S --> CS["Cosine Similarity"]
```

- [[Text Embeddings]] — vector biểu diễn ý nghĩa văn bản.
- [[Vector Database]] — lưu và tìm kiếm nhanh các vector.
- [[Cosine Similarity]] — độ đo tương đồng dựa trên góc giữa hai vector.
- [[VoyageAI]] — dịch vụ tạo embedding khi dùng Claude cho RAG.

## Điểm mạnh và giới hạn

- **Mạnh:** bắt được **từ đồng nghĩa**, cách diễn đạt khác nhau, ngữ cảnh của câu hỏi — điều khớp từng chữ không làm được.
- **Kém chính xác hơn** với **giá trị định danh tuyệt đối**: mã lỗi, mã danh mục, tên hàm, tên bảng, số hiệu.
- **Kém với từ viết tắt / thuật ngữ hiếm** — bị kéo về khái niệm chung chung hơn.
- **Chunk dài nhiều ý** — ý tổng quát lấn át từ khóa cụ thể.
- **Kém khi chunk bị mất ngữ cảnh** do cắt (xem [[Chunking]]).

→ Nhiều hệ thống dùng semantic search làm **nền tảng**, hoặc kết hợp thêm **keyword search** ([[BM25]]) / **lọc metadata** — xem [[Hybrid Search]].

## Liên kết

- Thuộc: [[Retrieval]]
- Embedding là gì, tạo thế nào: [[Text Embeddings]]
- Nhà cung cấp embedding model dùng cùng Claude: [[VoyageAI]]
- Cũng dùng độ tương đồng ngữ nghĩa, nhưng ở bước chia chunk: [[Semantic-Based Chunking]]
- Nền tảng về embedding (lưu ý: embedding theo token trong LLM khác text embedding dùng cho tìm kiếm): [[Vòng đời Request (Request Lifecycle)]]
