---
tags:
  - ai
  - llm
  - rag
aliases:
  - Chia theo câu
up: "[[Chunking]]"
---

# Sentence-Based Chunking (Chia theo câu)

Tách văn bản thành câu (bằng regex), rồi **gom một số câu** thành một chunk. Là **điểm cân bằng thực tế**:

- So với [[Size-Based Chunking]]: **không cắt ngang câu**.
- So với [[Semantic-Based Chunking]]: **không cần embedding/mô hình NLP** để đo độ tương đồng → nhanh và dễ triển khai hơn nhiều.

**Overlap theo câu** (`overlap_sentences`): chunk sau lặp lại vài câu cuối của chunk trước (vd. `1`) để giữ mạch nối.

## Code mẫu (Python)

```python
import re

def chunk_by_sentence(text, max_sentences_per_chunk=5, overlap_sentences=1):
    sentences = re.split(r"(?<=[.!?])\s+", text)

    chunks = []
    start_idx = 0

    while start_idx < len(sentences):
        end_idx = min(start_idx + max_sentences_per_chunk, len(sentences))
        current_chunk = sentences[start_idx:end_idx]
        chunks.append(" ".join(current_chunk))

        start_idx += max_sentences_per_chunk - overlap_sentences

        if start_idx < 0:
            start_idx = 0

    return chunks
```

- Regex: cắt tại **khoảng trắng** (`\s+`) đứng sau `.` `!` `?`. **Lookbehind** `(?<=...)` giữ dấu câu lại ở cuối câu trước.
- Mỗi chunk lấy tối đa `max_sentences_per_chunk` câu, ghép bằng dấu cách.
- Bước nhảy = `max_sentences_per_chunk - overlap_sentences` → chừa lại số câu gối đầu cho chunk sau.

## Lưu ý thực tế

- **Tham số:** đảm bảo `0 <= overlap_sentences < max_sentences_per_chunk`. Nếu overlap ≥ max, bước nhảy ≤ 0 → **lặp vô hạn** (nhánh `if start_idx < 0` không ngăn được).
- **Chunk cuối có thể thừa:** khi overlap > 0, vòng lặp có thể tạo thêm một chunk chỉ chứa các câu đã có ở chunk trước (vd. 5 câu, max 5, overlap 1 → chunk 2 chỉ có câu 5). Cách sửa: thêm `if end_idx == len(sentences): break` ngay sau `chunks.append(...)`.
- **Regex tách nhầm** ở chữ viết tắt có khoảng trắng theo sau (`e.g.`, `Dr.`, `Mr.`); văn bản không dùng dấu câu chuẩn thì không tách được. Số thập phân (`3.14`) hay phiên bản (`v1.2`) không bị regex này tách vì sau dấu chấm không có khoảng trắng.
- **Kích thước không đều:** cùng 5 câu nhưng số token có thể chênh lệch lớn → thường kết hợp thêm **giới hạn ký tự/token tối đa** hoặc ranh giới đoạn/mục.

## Liên kết

- Thuộc: [[Chunking]]
- Cùng nhóm: [[Size-Based Chunking]], [[Structure-Based Chunking]], [[Semantic-Based Chunking]]
