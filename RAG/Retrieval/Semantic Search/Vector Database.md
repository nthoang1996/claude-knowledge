---
tags:
  - ai
  - llm
  - rag
aliases:
  - Vector Database
  - Vector DB
  - Cơ sở dữ liệu vector
up: "[[Semantic Search]]"
---

# Vector Database (Cơ sở dữ liệu vector)

CSDL chuyên biệt, tối ưu để **lưu trữ, so sánh và tìm kiếm nhanh** vector embedding. Mỗi vector thường đi kèm **nội dung chunk gốc** và **metadata** (tên file, mục, nguồn).

## Gắn vector với văn bản gốc

Từ vector **không khôi phục trực tiếp** được văn bản, trong khi bước **Generation** cần **text thật** để đưa vào prompt → mỗi vector phải đi kèm **văn bản gốc** hoặc **tham chiếu** tới nó.

| Cách lưu | Kho vector chứa | Ưu điểm | Đánh đổi |
| --- | --- | --- | --- |
| **Trực tiếp trong metadata** | Vector + chuỗi chunk (vd. `{"content": chunk}`) | Đơn giản, đủ thông tin ngay, không cần tra thêm; hợp quy mô vừa và nhỏ | Chunk dài, số lượng lớn → kho vector phình to |
| **Tham chiếu** (*reference*) | Vector + `chunk_id` / vị trí file, bản ghi; text nằm ở database, object store hoặc file riêng | Kho vector gọn, quản lý và cập nhật văn bản tập trung | Thêm bước lấy text theo ID; phải giữ tham chiếu đồng bộ với dữ liệu gốc |

> Sửa văn bản ở kho gốc **không tự cập nhật vector** → chunk đổi nội dung thì phải embed lại.

## Vì sao cần

- So câu hỏi với **từng vector một** (duyệt tuyến tính) sẽ chậm dần khi kho có hàng chục nghìn đến hàng triệu chunk.
- Vector database dùng **chỉ mục** (vd. **HNSW**, **IVF**) để tìm **láng giềng gần nhất** nhanh hơn nhiều.
- Các chỉ mục này là tìm kiếm **xấp xỉ** (**ANN** — *Approximate Nearest Neighbor*): đánh đổi một phần độ chính xác lấy tốc độ, nên có thể bỏ sót vài kết quả gần nhất.

## Khi nào chưa cần

Ví dụ nhỏ hoặc **prototype**: có thể giữ vector trong **bộ nhớ** (vd. list Python) hoặc **file cục bộ**. Hệ thống lớn thì vector database là lựa chọn chuẩn.

## Liên kết

- Thuộc: [[Semantic Search]]
- Dữ liệu được lưu: [[Text Embeddings]]
- Vị trí trong luồng RAG: [[RAG Pipeline]]
