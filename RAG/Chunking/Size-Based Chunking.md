---
tags:
  - ai
  - llm
  - rag
aliases:
  - Fixed-size Chunking
  - Chia theo kích thước cố định
up: "[[Chunking]]"
---

# Size-Based Chunking (Chia theo kích thước cố định)

Chia văn bản thành các đoạn **dài xấp xỉ bằng nhau** (theo ký tự, từ hoặc token). Vd. văn bản 325 ký tự → 3 chunk, mỗi chunk khoảng 108 ký tự.

**Ưu điểm:** dễ cài đặt nhất, dùng được cho mọi loại văn bản mà không cần hiểu cấu trúc tài liệu.

## Nhược điểm

- **Cắt ngang** từ hoặc câu.
- **Mất ngữ cảnh** từ đoạn văn bản xung quanh.
- **Tiêu đề mục bị tách** khỏi nội dung bên dưới.

## Overlap (phần gối đầu)

`chunk_overlap`: chunk sau **lặp lại một số ký tự cuối** của chunk trước (vd. `20`) → câu chữ và ngữ cảnh ở chỗ tiếp giáp liền mạch hơn. Chỉ **giảm nhẹ**, không giải quyết triệt để ranh giới cấu trúc (tiêu đề, đoạn văn).

## Code mẫu (Python)

```python
def chunk_by_char(text, chunk_size=150, chunk_overlap=20):
    chunks = []
    start_idx = 0

    while start_idx < len(text):
        end_idx = min(start_idx + chunk_size, len(text))
        chunk_text = text[start_idx:end_idx]
        chunks.append(chunk_text)

        start_idx = (
            end_idx - chunk_overlap if end_idx < len(text) else len(text)
        )

    return chunks
```

- `min(...)`: giữ `end_idx` không vượt quá độ dài `text`.
- Chưa hết văn bản → `start_idx` **lùi lại** `chunk_overlap` ký tự so với `end_idx` để tạo phần giao nhau.
- Đã tới cuối → gán `start_idx = len(text)` để thoát vòng lặp. Nếu vẫn lùi lại thì với `chunk_overlap > 0` sẽ **lặp vô hạn** ở đoạn cuối.

## Lưu ý thực tế

- Đảm bảo `0 <= chunk_overlap < chunk_size` (code mẫu **không tự kiểm tra**). Nếu overlap ≥ size và văn bản dài hơn một chunk, `start_idx` không tiến lên → **lặp vô hạn**.
- Hàm đếm theo **ký tự**, còn giới hạn context và chi phí LLM tính theo **token** → cần kiểm tra số token thực tế của từng chunk.

## Liên kết

- Thuộc: [[Chunking]]
- Cùng nhóm: [[Structure-Based Chunking]], [[Semantic-Based Chunking]], [[Sentence-Based Chunking]]
