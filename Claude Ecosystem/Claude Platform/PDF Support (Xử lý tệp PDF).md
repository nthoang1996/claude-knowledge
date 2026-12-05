---
tags:
  - claude/nen-tang
aliases:
  - PDF Support
  - Xử lý PDF
  - Document block
up: "[[Claude Platform]]"
---

# PDF Support (Xử lý tệp PDF)

Claude **đọc và phân tích trực tiếp tệp PDF** — hữu ích cho các bài toán xử lý tài liệu (document processing).

## Điểm cốt lõi

- **Gửi thẳng file PDF** — không cần tự tách text, chuyển từng trang thành ảnh hay chạy OCR bên ngoài trước.
- **Giống [[Vision (Xử lý hình ảnh)|Vision]]** — luồng message (`user`/`assistant`) và kỹ thuật viết prompt gần như tương tự xử lý ảnh.
- **Khác ở cấu trúc block** — dùng `document` block (thay cho `image` block), `media_type` là `application/pdf`.

## Claude trích xuất được gì từ PDF

Không chỉ lấy text thô — Claude hiểu đủ mọi thành phần của tài liệu:

| Thành phần | Claude làm được |
| --- | --- |
| **Text content** | Đọc hiểu chữ xuyên suốt các trang, nắm ngữ cảnh/ý nghĩa |
| **Images and charts** | Phân tích ảnh, sơ đồ, biểu đồ nhúng trong PDF (như [[Vision (Xử lý hình ảnh)]]) |
| **Tables and data relationships** | Nhận diện hàng/cột, quan hệ giữa các ô → tổng hợp, so sánh, tính toán |
| **Document structure and formatting** | Hiểu phân cấp heading, mục lục, bố cục (tiêu đề chính, mục phụ, chú thích) |

- **One-stop solution** — một luồng duy nhất thay cho việc ghép nhiều công cụ (tách text + đọc bảng + OCR ảnh), dùng cho tóm tắt, phân tích dữ liệu hay trích xuất thông tin cụ thể.
- Ví dụ: bài Wikipedia về Trái Đất lưu thành `earth.pdf`, nhiều nội dung phức tạp → Claude vẫn tóm tắt chính xác trong một câu (code bên dưới).

## Chuyển code ảnh sang PDF

Chỉ cần đổi 4 chỗ so với code gửi ảnh (xem [[Vision (Xử lý hình ảnh)#Cấu trúc gửi ảnh (Python)]]):

| | Ảnh | PDF |
| --- | --- | --- |
| File nguồn mở trên đĩa | `image.png` | `earth.pdf` (file `.pdf` bất kỳ) |
| Tên biến (quy ước) | `image_bytes` | `file_bytes` |
| `type` của block | `image` | `document` |
| `source.media_type` | `image/png`, `image/jpeg`... | `application/pdf` |

**Giữ nguyên:** encode base64, đặt block vào `user` message cùng `text` block, gọi hàm chat.

## Cấu trúc gửi PDF (Python)

```python
import base64

# 1. Đọc nhị phân → base64 → chuỗi UTF-8 để nhúng vào JSON
with open("earth.pdf", "rb") as f:
    file_bytes = base64.standard_b64encode(f.read()).decode("utf-8")

# 2. Khởi tạo lịch sử hội thoại
messages = []

# 3. user message = document block + text block
add_user_message(messages, [
    {
        "type": "document",
        "source": {"type": "base64", "media_type": "application/pdf", "data": file_bytes},
    },
    {"type": "text", "text": "Summarize the document in one sentence"},
])

# 4. Gửi lên Claude → nhận bản tóm tắt 1 câu
chat(messages)
```

- `document` block: `source` gồm `type: "base64"`, `media_type: "application/pdf"`, `data` (chuỗi base64).
- `text` block: yêu cầu xử lý tài liệu.
- `add_user_message` / `chat`: helper tự viết để gắn message vào history và gọi API (xem [[Stateless API & Hội thoại nhiều lượt]]).

## Liên kết

- Thuộc nhóm: [[Claude Platform]]
- Tương tự: [[Vision (Xử lý hình ảnh)]] (cùng luồng message & kỹ thuật prompt)
- Quản lý history nhiều lượt: [[Stateless API & Hội thoại nhiều lượt]]
- Ép kết quả trích xuất về JSON: [[Structured Output (Ép đầu ra JSON thuần)]]
