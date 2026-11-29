---
tags:
  - ai
  - llm
  - rag
aliases:
  - Chunking
  - Chia chunk
up: "[[RAG]]"
---

# Chunking (Chia nhỏ tài liệu)

**Chunking** là bước tiền xử lý của [[RAG]]: cắt tài liệu thành các đoạn nhỏ (**chunk**) để lập chỉ mục và truy xuất. **Không có cách chia nào đúng cho mọi loại tài liệu** — mỗi cách đều có **trade-off** tùy cấu trúc văn bản và bài toán.

## Vì sao quan trọng

Cách chia chunk ảnh hưởng trực tiếp tới việc **retrieval** có lấy đúng dữ liệu hay không. Chia kém → ngữ cảnh **không liên quan (nhiễu)** lọt vào prompt → câu trả lời **sai lệch hoàn toàn**.

**Ví dụ — nhầm ngữ cảnh do từ đa nghĩa:**

- Tài liệu có hai mục riêng: *Medical research* và *Software engineering*.
- Câu hỏi: *"How many bugs did engineers fix this year?"*
- **"bug"** vừa là lỗi phần mềm, vừa có thể chỉ mầm bệnh (vi khuẩn, virus). Nếu chunk bị mất ngữ cảnh của mục (cắt ngang) hoặc gộp lẫn hai mục, hệ thống có thể lấy nhầm đoạn y khoa chỉ vì nó chứa từ *"bug"* → trả lời câu hỏi phần mềm bằng dữ liệu y khoa.

## Các phương pháp

```mermaid
flowchart TD
    C["Chunking"] --> S["Size-Based<br/>(kích thước cố định)"]
    C --> T["Structure-Based<br/>(theo cấu trúc)"]
    C --> M["Semantic-Based<br/>(theo ngữ nghĩa)"]
    C --> N["Sentence-Based<br/>(theo câu)"]
```

- [[Size-Based Chunking]] — chia đoạn dài xấp xỉ nhau, giảm mất ngữ cảnh bằng **overlap**; kèm code Python.
- [[Structure-Based Chunking]] — tách theo tiêu đề, đoạn, mục; chunk trọn ý nhưng cần tài liệu có cấu trúc rõ.
- [[Semantic-Based Chunking]] — gom các câu cùng mạch ý dựa trên độ tương đồng ngữ nghĩa.
- [[Sentence-Based Chunking]] — gom một số câu thành chunk; **trung hòa** giữa Size-Based và Semantic-Based, kèm code Python.

## So sánh các cách chia

| Tiêu chí | Size-Based | Structure-Based | Semantic-Based | Sentence-Based |
| --- | --- | --- | --- | --- |
| Cơ chế | Độ dài cố định, thường có **overlap** | Theo tiêu đề, chương, mục | Theo độ tương đồng ngữ nghĩa giữa các câu | Gom N câu, overlap theo câu |
| Điểm mạnh | Đơn giản, áp dụng mọi tài liệu, dễ kiểm soát token | Chunk sạch, đúng phân mục | Giữ mạch ý tự nhiên nhất | Không cắt ngang câu, nhẹ và dễ làm |
| Hạn chế | Dễ cắt ngang câu/ý, tách rời tiêu đề | Cần cấu trúc rõ; độ dài không đều | Tốn tài nguyên tính toán, phức tạp hơn | Regex có thể tách nhầm; số token không đều |

## Chọn cách chia

Không có chiến lược **tốt nhất cho mọi trường hợp** — tùy **loại tài liệu**, **kiểu câu hỏi** và mức đánh đổi giữa **độ phức tạp triển khai/bảo trì** với **chất lượng chunk**.

| Tình huống | Nên chọn |
| --- | --- |
| **Kiểm soát được định dạng** (báo cáo nội bộ, tài liệu kỹ thuật, Markdown có heading rõ), cấu trúc ổn định | [[Structure-Based Chunking]] |
| Đa số **văn bản thông thường** | [[Sentence-Based Chunking]] |
| **Mọi loại nội dung**, kể cả **code** hoặc dữ liệu không có ranh giới câu/mục chuẩn | [[Size-Based Chunking]] (phương án dự phòng đáng tin cậy nhất) |

**Size-Based + overlap thường là mặc định trong production:**

- Ít giả định về đầu vào → hiếm khi làm **gãy pipeline** khi gặp file lạ, log, code, văn bản lẫn lộn.
- Kích thước chunk tương đối đều → dễ ước lượng **token và chi phí**.
- **"Đủ tốt"**: ngữ nghĩa có thể không tối ưu bằng chia theo cấu trúc/ngữ nghĩa, nhưng overlap giữ đủ ngữ cảnh tiếp giáp.

**Quy trình thực tế:** bắt đầu bằng phương án đơn giản, ổn định (Size-Based + overlap, có thể kết hợp ranh giới cấu trúc) → **kiểm thử** trên bộ câu hỏi mẫu xem có truy xuất **đủ ngữ cảnh** không → tinh chỉnh theo kết quả.

## Liên kết

- Thuộc: [[RAG]]
- Bước tiếp theo: [[Retrieval]]
