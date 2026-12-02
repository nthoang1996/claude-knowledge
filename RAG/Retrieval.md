---
tags:
  - ai
  - llm
  - rag
aliases:
  - Retrieval
  - Truy xuất chunk
up: "[[RAG]]"
---

# Retrieval (Truy xuất chunk liên quan)

**Retrieval** là bước của [[RAG]] diễn ra sau [[Chunking]]: khi có câu hỏi, hệ thống tìm trong kho chunk, **chấm điểm / xếp hạng** và lấy ra các đoạn khớp nhất với ý định câu hỏi. Về bản chất đây là **bài toán tìm kiếm** (*search problem*).

**Vai trò quyết định:** chunk tốt đến đâu mà tìm **nhầm** hoặc **bỏ sót** đoạn chứa câu trả lời thì mô hình vẫn không đủ ngữ cảnh đúng để trả lời.

## Các hướng tiếp cận

```mermaid
flowchart TD
    R["Retrieval"] --> K["BM25<br/>(Lexical search)"]
    R --> S["Semantic Search<br/>(Vector)"]
    R --> H["Hybrid Search<br/>+ Reranking"]
```

| Hướng | Cơ chế | Điểm mạnh | Hạn chế |
| --- | --- | --- | --- |
| **Keyword / Lexical** (vd. **BM25**) | Khớp từ, cụm từ xuất hiện trực tiếp trong chunk | Câu hỏi chứa **mã lỗi, tên hàm, tên bảng**, thuật ngữ chính xác | Kém khi dùng từ đồng nghĩa, diễn đạt khác |
| **Semantic / Vector** | Chuyển câu hỏi và chunk thành **vector** biểu diễn ý nghĩa, tìm đoạn gần nghĩa nhất | Xử lý tốt cách diễn đạt khác nhau | Có thể nhầm khi **từ khóa đặc thù** là yếu tố quan trọng |
| **Hybrid + Reranking** | Kết hợp keyword và semantic, rồi **rerank** top kết quả trước khi đưa vào prompt | Tận dụng cả hai, đưa chunk sát câu hỏi nhất vào prompt | Hệ thống phức tạp hơn |

Chọn hướng nào tùy **mức độ phức tạp** của hệ thống.

Chi tiết:

- [[Semantic Search]] — cách phổ biến nhất; dùng **text embedding** và độ tương đồng vector.
- [[BM25]] — lexical search: TF, IDF, chuẩn hóa độ dài; mạnh với mã lỗi, ID, tên riêng.
- [[Hybrid Search]] — chạy song song hai cách, gộp thứ hạng bằng **RRF**, có thể **rerank**.

## Liên kết

- Thuộc: [[RAG]]
- Bước trước: [[Chunking]]
- Tìm kiếm ngữ nghĩa bằng embedding: [[Semantic Search]]
- Tìm kiếm theo từ khóa: [[BM25]]
- Kết hợp cả hai: [[Hybrid Search]]
