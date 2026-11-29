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

## Hai cách chia phổ biến

| Tiêu chí | Kích thước cố định (*equal-sized portions*) | Theo cấu trúc (*headers and sections*) |
| --- | --- | --- |
| Cách làm | Cắt theo số ký tự/từ/token tương đương, thường có **overlap** (phần gối đầu) | Cắt theo tiêu đề (H1, H2), chương, mục, ranh giới logic |
| Ưu điểm | Dễ cài đặt, kích thước đều, dễ kiểm soát token đưa vào prompt | Giữ trọn ý theo chủ đề, bám sát cấu trúc tài liệu gốc |
| Hạn chế | Dễ cắt ngang câu/ý, tách rời tiêu đề khỏi nội dung | Độ dài không đều: mục quá dài (vượt ngưỡng token), mục quá ngắn |

## Chọn cách chia

- Dựa trên **đặc thù tài liệu**: tài liệu kỹ thuật/specification phân mục rõ ràng hợp chia theo cấu trúc hơn văn bản trần thuật liên tục.
- **Kiểm thử** trên bộ câu hỏi mẫu để đo xem hệ thống có truy xuất **đủ ngữ cảnh** không.

## Liên kết

- Thuộc: [[RAG]]
