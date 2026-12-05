---
tags:
  - claude/nen-tang
aliases:
  - Vision
  - Vision Capabilities
  - Năng lực thị giác
up: "[[Claude Platform]]"
---

# Vision (Xử lý hình ảnh)

Khả năng **nhận ảnh làm đầu vào** bên cạnh văn bản (multimodal input). Claude không chỉ "đọc" ảnh mà thực hiện nhiều dạng phân tích trực quan khác nhau — **tác vụ cụ thể do prompt quyết định**.

```mermaid
graph TD
    V["Vision"] --> D["Mô tả ảnh"]
    V --> C["So sánh nhiều ảnh"]
    V --> O["Đếm đối tượng"]
    V --> A["Phân tích phức tạp"]
```

## Các khả năng chính

| Khả năng | Nội dung |
| --- | --- |
| **Image Description** | Nhận diện đối tượng, bối cảnh, chữ trong ảnh (OCR), sơ đồ |
| **Image Comparison** | Gửi nhiều ảnh cùng lúc → tìm điểm giống/khác, theo dõi thay đổi theo thời gian |
| **Object Counting** | Xác định và đếm số lượng vật thể cụ thể trong khung hình |
| **Complex Visual Analysis** | Trích xuất dữ liệu từ biểu đồ, đọc bản vẽ kỹ thuật, phân tích UI/UX, giải bài toán logic hình học |

## Kỹ thuật prompt cho ảnh (Visual Prompting)

Prompt cho ảnh cũng cần tối ưu như prompt text — prompt ngắn/chung chung → đoán mò, đếm sai. Ba kỹ thuật chính: hướng dẫn từng bước phân tích, one-shot/multi-shot, chia nhỏ tác vụ.

- Chi tiết + ví dụ (đếm bi từng bước, one-shot với ảnh mẫu): [[Visual Prompting]]
- Ứng dụng thực tế (chấm điểm nguy cơ cháy từ ảnh vệ tinh, prompt 5 bước): [[Fire Risk Assessment (Ví dụ thực hành)]]

## Luồng message

Vision **không có luồng riêng** — dùng y hệt hội thoại text chuẩn (`user` / `assistant`):

```mermaid
sequenceDiagram
    participant App as Client/Server
    participant C as Claude
    App->>C: user: [image block + text block]
    C-->>App: assistant: [text block] ("I see a tall tree")
```

- Không đổi cách quản lý vòng lặp hội thoại hay cấu trúc vai trò.
- **Multi-turn:** vẫn append `user`/`assistant` vào `messages` như thường → Claude nhớ cả ảnh đã gửi lẫn câu trả lời trước (ảnh nằm trong history nên **mỗi lượt sau vẫn tính token ảnh** — xem [[Stateless API & Hội thoại nhiều lượt]]).

## Giới hạn khi gửi ảnh qua API

| Giới hạn | Giá trị |
| --- | --- |
| Số ảnh / request (tính trên mọi message) | **600** (model context 200k: **100**) |
| Dung lượng / ảnh | **10 MB** *sau khi* base64 (base64 to hơn file gốc ~33%) |
| Kích thước (width/height) | 1 ảnh: **8000px**; nhiều ảnh: **2000px** mỗi chiều |
| Nguồn ảnh | Chuỗi **base64** hoặc **URL** |

### Cách tính token

$$\text{tokens} = \lceil \text{width} / 28 \rceil \times \lceil \text{height} / 28 \rceil$$

- Làm tròn lên (ceiling) → ảnh càng lớn, càng tốn input token. Nên resize ảnh trước khi gửi nếu không cần chi tiết cao.

## Cấu trúc gửi ảnh (Python)

`content` của `user` message là **list các block**: thường 1 `image` block + 1 `text` block.

```python
import base64

with open("image.png", "rb") as f:
    image_bytes = base64.standard_b64encode(f.read()).decode("utf-8")

add_user_message(messages, [
    {
        "type": "image",
        "source": {"type": "base64", "media_type": "image/png", "data": image_bytes},
    },
    {"type": "text", "text": "Mô tả nội dung ảnh này"},
])
```

- Đọc file ở chế độ nhị phân `"rb"` → `base64.standard_b64encode` → `.decode("utf-8")` thành chuỗi để nhúng vào JSON.
- `source.media_type`: MIME type của ảnh (`image/png`, `image/jpeg`...).
- `text` block: câu hỏi/hướng dẫn phân tích đi kèm ảnh.
- `add_user_message`: hàm helper gắn block vào lịch sử `messages` (xem [[Stateless API & Hội thoại nhiều lượt]]).

## Liên kết

- Thuộc nhóm: [[Claude Platform]]
- Note con: [[Visual Prompting]], [[Fire Risk Assessment (Ví dụ thực hành)]]
- Tài liệu PDF (cùng luồng, khác block `document`): [[PDF Support (Xử lý tệp PDF)]]
- Cách định hướng tác vụ qua prompt: [[System Prompt]]
- Ép kết quả phân tích (vd số liệu trích từ biểu đồ) về JSON: [[Structured Output (Ép đầu ra JSON thuần)]]
