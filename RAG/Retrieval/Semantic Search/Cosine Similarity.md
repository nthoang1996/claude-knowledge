---
tags:
  - ai
  - llm
  - rag
aliases:
  - Cosine Similarity
  - Độ tương đồng cosine
up: "[[Semantic Search]]"
---

# Cosine Similarity (Độ tương đồng cosine)

Độ đo phổ biến để chấm độ giống nhau giữa hai vector embedding, dựa trên **góc θ** giữa chúng thay vì khoảng cách đường thẳng.

$$\text{cosine\_similarity}(A, B) = \frac{A \cdot B}{\lVert A \rVert \, \lVert B \rVert} = \cos(\theta)$$

Khi hai vector **đã chuẩn hóa** (độ dài = 1), công thức rút gọn thành **dot product** `A · B` → tính rất nhanh.

## Ý nghĩa giá trị

| cos(θ) | Góc θ | Ý nghĩa |
| --- | --- | --- |
| `1` | 0° | Cùng hướng hoàn toàn — tương đồng cao nhất |
| Gần `1` | Nhỏ | Nội dung / ý nghĩa gần nhau |
| `0` | 90° | Vuông góc — hai hướng không có sự tương đồng |
| Âm, tới `-1` | Trên 90°, tới 180° | Hướng ngược nhau |

- Với text embedding thật, khoảng điểm thực tế **tùy model**. Điểm âm hoặc `-1` **không nên hiểu máy móc** là hai câu "trái nghĩa".
- Điểm dùng tốt nhất để **xếp hạng tương đối**; không có ngưỡng "liên quan" chung cho mọi model.
- Một số vector database trả về **cosine distance** = `1 − cosine similarity` → **càng nhỏ** càng gần. Cần kiểm tra khi đọc kết quả.

## Dùng trong retrieval

Tính điểm giữa câu hỏi và các chunk → xếp hạng **cao xuống thấp** → lấy **top-k**. Có thể thêm **ngưỡng điểm** (*score threshold*) để loại chunk kém liên quan.

## Liên kết

- Thuộc: [[Semantic Search]]
- Ví dụ tính bằng số: [[RAG Pipeline]]
- Nơi thực hiện tìm kiếm: [[Vector Database]]
- Vector đầu vào: [[Text Embeddings]]
