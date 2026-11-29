---
tags:
  - ai
  - llm
  - rag
aliases:
  - Semantic Chunking
  - Chia theo ngữ nghĩa
up: "[[Chunking]]"
---

# Semantic-Based Chunking (Chia theo ngữ nghĩa)

Chia dựa trên **ý nghĩa** giữa các câu, thay vì số ký tự hay dấu hiệu cấu trúc. Là phương pháp **tinh vi nhất** trong các cách chia.

## Cách hoạt động

1. **Tách câu:** chia văn bản thành từng câu.
2. **Đo độ liên quan ngữ nghĩa** giữa các câu liên tiếp bằng kỹ thuật NLP (thường là so độ tương đồng của **embedding** câu, hoặc dùng mô hình đánh giá tương đồng).
3. **Gom nhóm:** độ tương đồng giữa hai câu kế nhau **giảm mạnh** (chuyển chủ đề) → đặt điểm ngắt; các câu liên quan chặt chẽ nằm chung một chunk.

## Ưu điểm

Chunk **gắn kết ngữ nghĩa** cao nhất, giữ trọn mạch ý kể cả khi tài liệu không có heading rõ ràng hoặc các ý dài ngắn không đều.

## Đánh đổi

- **Tốn tính toán** (*computationally expensive*): phải phân tích/embedding từng câu của toàn bộ tài liệu ở bước tiền xử lý.
- **Triển khai phức tạp:** phải chọn mô hình/thuật toán đo tương đồng và tinh chỉnh **threshold** (ngưỡng cắt) để chunk không quá vụn hoặc quá dài.

## Liên kết

- Thuộc: [[Chunking]]
- Cùng nhóm: [[Size-Based Chunking]], [[Structure-Based Chunking]], [[Sentence-Based Chunking]]
