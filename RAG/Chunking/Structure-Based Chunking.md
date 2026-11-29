---
tags:
  - ai
  - llm
  - rag
aliases:
  - Chia theo cấu trúc
up: "[[Chunking]]"
---

# Structure-Based Chunking (Chia theo cấu trúc)

Tách văn bản theo **cấu trúc tự nhiên** có sẵn: tiêu đề (*headers*), đoạn văn (*paragraphs*), phân mục (*sections*).

**Ưu điểm lớn nhất:** chunk **sạch, mạch lạc, trọn ý** — mỗi chunk thường là một chủ đề hoàn chỉnh, tiêu đề đi liền với nội dung.

## Code mẫu: tách theo heading `##` (Python)

```python
import re

def chunk_by_section(document_text):
    pattern = r"\n## "
    return re.split(pattern, document_text)
```

- Pattern: xuống dòng, rồi `##` và một dấu cách (heading cấp 2 của Markdown), dùng làm điểm cắt. Không khớp `###` trở xuống.
- `re.split(...)` trả về danh sách các đoạn, mỗi đoạn ứng với một section. Phần đứng trước heading `##` đầu tiên thành một đoạn riêng.
- Chuỗi khớp pattern **bị loại bỏ** → các chunk tách ra mất ký hiệu `##` (chữ của tiêu đề vẫn còn).

## Điều kiện áp dụng

- Hiệu quả nhất khi tài liệu có **cấu trúc rõ ràng**: Markdown, HTML, tài liệu kỹ thuật phân cấp.
- **Khó dùng** với plain text, hoặc PDF scan / dàn trang phức tạp không có dấu hiệu tiêu đề đồng nhất.

## Hạn chế: kích thước chunk không đều

Một section có thể quá dài (vượt ngưỡng token mong muốn) hoặc quá ngắn. Thực tế thường kết hợp:

- **Chia nhỏ tiếp** các section quá lớn (vd. bằng [[Size-Based Chunking]]).
- **Gắn tiêu đề cấp cha** (`#`, `##`) vào chunk để không mất ngữ cảnh phân cấp.

## Liên kết

- Thuộc: [[Chunking]]
- Cùng nhóm: [[Size-Based Chunking]], [[Semantic-Based Chunking]], [[Sentence-Based Chunking]]
