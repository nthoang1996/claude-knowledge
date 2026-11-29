---
tags:
  - ai
  - llm
  - rag
aliases:
  - Text Embeddings
  - Text Embedding
  - Nhúng văn bản
up: "[[Semantic Search]]"
---

# Text Embeddings (Nhúng văn bản)

**Text embedding** là một **vector** (danh sách số) đại diện cho **ý nghĩa và ngữ cảnh** của một đoạn văn bản (từ, câu hoặc chunk). Chuyển sang dạng số để máy tính tính được **khoảng cách, góc, độ tương đồng** giữa các văn bản một cách nhanh chóng.

## Cách tạo

```mermaid
graph LR
    T["Văn bản<br/>(câu hỏi / chunk)"] --> M["Embedding model"] --> V["Vector số<br/>độ dài cố định"]
```

1. Gửi văn bản vào **embedding model** — loại mô hình chuyên tạo embedding, **khác** mô hình sinh câu trả lời như Claude. Anthropic không cung cấp model embedding riêng, thường khuyên dùng nhà cung cấp khác (vd. [[VoyageAI]]).
2. Nhận về vector có **độ dài cố định**, thường hàng trăm đến hàng nghìn số thực — gọi là số chiều (**dimensions**).

## Ý nghĩa các con số

- Giá trị thường nằm trong khoảng **-1 đến +1**. Đây thường là hệ quả của việc **chuẩn hóa vector** (độ dài = 1); không phải mọi model đều chuẩn hóa → kiểm tra tài liệu của model.
- Có thể hình dung mỗi số như một **điểm số đặc trưng**: *"số 1 đo độ vui vẻ"*, *"số 2 đo mức độ nói về đại dương"*. Đây **chỉ là ví von cho dễ hiểu**, không phải cấu trúc thật.
- Các đặc trưng được model **tự học khi huấn luyện** (*learned during training*) trên lượng lớn văn bản, không do con người định nghĩa từng chiều.
- **Biểu diễn phân tán** (*distributed representation*): một khái niệm trải trên **nhiều chiều**, một chiều cũng có thể góp phần biểu diễn **nhiều sắc thái** → con người thường **không diễn giải trực tiếp** được từng con số.
- Văn bản **gần nghĩa** → vector **gần nhau** trong không gian.

→ Trong RAG không cần giải mã từng chiều, chỉ cần **quan hệ tương đối giữa các vector** (độ tương đồng / khoảng cách giữa câu hỏi và từng chunk).

## Lưu ý khi triển khai

- Chất lượng tìm kiếm phụ thuộc việc model có nắm tốt **ngôn ngữ và lĩnh vực** của dữ liệu hay không → tính đến điều này khi chọn model.
- Tài liệu (lúc đánh chỉ mục) và câu hỏi (lúc truy vấn) phải dùng **cùng một embedding model** — vector từ hai model khác nhau không so sánh được với nhau.
- **Đổi embedding model** → phải **tạo lại toàn bộ vector** cho kho chunk (**re-index**).

## Liên kết

- Thuộc: [[Semantic Search]] — so vector câu hỏi với vector chunk (vd. **cosine similarity**) để xếp hạng
- Dùng cả ở bước chia chunk: [[Semantic-Based Chunking]]
- Khác với embedding theo token bên trong LLM: [[Vòng đời Request (Request Lifecycle)]]
