---
tags:
  - ai
  - llm
  - rag
aliases:
  - VoyageAI
  - Voyage AI
up: "[[Semantic Search]]"
---

# VoyageAI (Embedding cho RAG với Claude)

**VoyageAI** (thuộc **MongoDB**) là nhà cung cấp **embedding model** được tài liệu Anthropic đề xuất. Cần dịch vụ riêng vì **Anthropic không có embedding model** hay endpoint tạo embedding: Claude lo sinh câu trả lời / tool call, còn vector cho chunk và câu hỏi do VoyageAI tạo (xem [[Text Embeddings]]).

## Thiết lập

1. Đăng ký **tài khoản VoyageAI** — tách biệt với tài khoản Anthropic.
2. Tạo **API key** trong dashboard (có mức miễn phí để thử; hạn mức xem tài liệu hiện hành).
3. Lưu key vào **biến môi trường**, không hardcode vào code. Ví dụ file `.env`:

```env
VOYAGE_API_KEY="your_key_here"
```

> File `.env` **không tự được nạp** vào biến môi trường — cần công cụ nạp (vd. `python-dotenv` với Python, xem code bên dưới) hoặc framework có hỗ trợ sẵn.

## Tạo embedding bằng Python

Cài đặt (trong notebook; ở terminal thì bỏ `%`). `python-dotenv` cần cho `load_dotenv()`:

```python
%pip install voyageai python-dotenv
```

```python
from dotenv import load_dotenv
import voyageai

load_dotenv()               # nạp VOYAGE_API_KEY từ .env
client = voyageai.Client()  # tự đọc VOYAGE_API_KEY

def generate_embedding(text, model="voyage-3-large", input_type="query"):
    result = client.embed([text], model=model, input_type=input_type)
    return result.embeddings[0]
```

- `client.embed()` nhận **list chuỗi**, trả về `result.embeddings` là list vector tương ứng → truyền 1 chuỗi thì lấy `[0]` (list `float`).
- `model` — `voyage-3-large` là model chất lượng cao cho truy xuất tổng quát; có thể đã có đời mới hơn, xem tài liệu hiện hành.
- `input_type` — cho model biết vai trò của văn bản để tối ưu vector:

| `input_type` | Dùng khi embed |
| --- | --- |
| `"query"` | Câu hỏi / truy vấn tìm kiếm |
| `"document"` | Chunk tài liệu lúc đánh chỉ mục |

> Hàm trên **mặc định** `"query"` → khi embed chunk phải truyền `input_type="document"`.

**Batch:** embed từng chunk một thì chậm và tốn nhiều lượt gọi API → gom nhiều chunk vào một lần gọi (mỗi request có **giới hạn** số chuỗi và tổng token, kho lớn phải chia nhiều batch):

```python
result = client.embed(chunks, model="voyage-3-large", input_type="document")
vectors = result.embeddings  # cùng thứ tự với chunks
```

Có vector mới là một nửa việc — bước tiếp theo là **so sánh vector** để xếp hạng chunk (xem [[Semantic Search]]).

## Lưu ý khi triển khai

- Pipeline Claude + VoyageAI dùng **hai API key**:

| Biến môi trường | Dùng để |
| --- | --- |
| `ANTHROPIC_API_KEY` | Gọi Claude sinh câu trả lời |
| `VOYAGE_API_KEY` | Tạo embedding cho bước tìm kiếm |

- Thêm `.env` vào **`.gitignore`** để không đẩy key lên repository.
- **Chọn model theo loại dữ liệu:** có các dòng cho văn bản tổng quát, đa ngôn ngữ, mã nguồn, đa phương thức (*multimodal*).

## Liên kết

- Thuộc: [[Semantic Search]]
- Khái niệm embedding: [[Text Embeddings]]
