---
tags:
  - claude/nen-tang
aliases:
  - Web Search Tool
  - web_search
up: "[[Claude Platform]]"
---

# Web Search Tool

Tool tìm kiếm web **dựng sẵn**, thuộc nhóm [[Built-in Tools (Server Tools)|Server tools]].

Claude lo **toàn bộ quy trình** phía server: tạo truy vấn → tìm kiếm → thu thập kết quả → tổng hợp. Dùng khi cần thông tin **mới / thời gian thực** hoặc kiến thức chuyên sâu ngoài dữ liệu huấn luyện. Không phải tự xây crawler hay tích hợp Search API bên thứ ba.

## Khi nào nên dùng (best use cases)

| Use case | Ví dụ |
| --- | --- |
| **Current events** — sự kiện, thông tin mới | Tin tức, xu hướng công nghệ, dữ liệu biến động liên tục |
| **Specialized information** — chuyên sâu, ngoài training data | Tài liệu kỹ thuật chuyên biệt, quy định pháp lý mới sửa, thông số sản phẩm ít phổ biến, thông tin dự án được công bố công khai |
| **Fact-checking** — kiểm chứng, tìm nguồn uy tín | Bài báo khoa học, cổng thông tin chính thức làm bằng chứng |
| **Research** cần dữ liệu cập nhật | Phân tích thị trường, so sánh sản phẩm, nghiên cứu đối thủ |

## Claude tự quyết định khi nào tìm

Chỉ cần đưa schema vào mảng `tools`, **không phải viết điều kiện** kích hoạt:

```python
tools = [web_search_schema]  # có thể kết hợp custom tool, text editor tool
```

- Câu hỏi cần thông tin mới hoặc tra cứu → Claude gọi `web_search`.
- Kiến thức chung, toán / logic, lập trình đơn giản → thường trả lời trực tiếp, **không tốn lượt search**.
- Đây là phán đoán của model, không phải quy tắc cố định → muốn tìm nhiều hay ít hơn thì hướng dẫn trong [[System Prompt]].
- Kết hợp với client tool: khi Claude gọi client tool (`stop_reason = "tool_use"`), code của bạn vẫn phải thực thi và trả `tool_result` như thường.

## Bật trên Console

- Admin của tổ chức có thể bật/tắt tại [Console → Settings → Capabilities](https://platform.claude.com/settings/capabilities), và giới hạn domain được tìm.
- **Mặc định là bật**, trừ khi admin đã tắt. Nếu đã tắt, request có khai báo tool này bị lỗi `400 invalid_request_error`.
- Tài liệu cũ ghi "phải tự bật trước tại `console.anthropic.com/settings/privacy`" → theo docs chính thức (kiểm tra 29/11/2026) không còn đúng.

## Khai báo

```json
{"type": "web_search_20250305", "name": "web_search", "max_uses": 5}
```

- Bắt buộc: `type` (loại + phiên bản) và `name` (luôn là `"web_search"`). `max_uses` là **tuỳ chọn**.
- `web_search_20250305` là bản cơ bản; `web_search_20260209` thêm **dynamic filtering** (Claude viết code lọc kết quả trước khi đưa vào context, từ Claude 4.6); `web_search_20260318` thêm `response_inclusion`.
- Tuỳ chọn: `max_uses` (giới hạn số lượt tìm), `allowed_domains` **hoặc** `blocked_domains` (không dùng cả hai), `user_location`.
- Chi phí: **$10 / 1.000 lượt tìm** + token (kết quả tìm được tính vào input token).
- Citations luôn bật; hiển thị output trực tiếp cho người dùng cuối thì **phải kèm trích dẫn**.
- Lỗi khi tìm kiếm vẫn trả HTTP 200, kèm `web_search_tool_result_error` + `error_code` (vd `max_uses_exceeded`, `too_many_requests`).

## `max_uses` và tìm kiếm nhiều bước

- **1 lượt tìm (1 use) ≠ 1 kết quả:** mỗi lượt trả về nhiều kết quả web.
- Chưa đủ thông tin, Claude có thể **tìm tiếp** dựa trên kết quả trước (tìm → đọc → tìm từ khoá liên quan).
- `max_uses` là **chốt chặn** số lượt tìm này → kiểm soát chi phí và token. Đây là mức tối đa, Claude có thể dùng ít hơn.
- Lượt tìm lỗi vẫn tính vào `max_uses` (nhưng không bị tính phí); vượt hạn mức → `max_uses_exceeded`.

## Giới hạn nguồn bằng `allowed_domains`

```json
{"type": "web_search_20250305", "name": "web_search", "max_uses": 5, "allowed_domains": ["nih.gov"]}
```

- Là **bộ lọc cứng** (không chỉ ưu tiên): kết quả và trích dẫn chỉ đến từ các domain trong danh sách; có thể khai báo nhiều domain.
- Dùng để **tăng độ tin cậy, giảm nhiễu**: y tế / tập luyện (`nih.gov`, gồm cả PubMed) thay vì blog thiếu kiểm chứng; tương tự với docs chính thức, văn bản pháp lý, tiêu chuẩn ngành, site đối tác. Chỉ áp dụng cho trang web search truy cập được, không dùng để tra portal nội bộ cần đăng nhập.
- Đánh đổi: danh sách hẹp hoặc câu hỏi lệch chủ đề → **ít kết quả**; vẫn nên đặt `max_uses` hợp lý.

| Quy tắc khai báo | Ví dụ |
| --- | --- |
| Không ghi scheme | `nih.gov`, không phải `https://nih.gov` |
| Tự gồm subdomain | `nih.gov` bao cả `pubmed.ncbi.nlm.nih.gov` |
| Ghi subdomain cụ thể → chỉ lấy subdomain đó | `docs.example.com` không gồm `example.com`, `api.example.com` |
| Lọc được theo path | `example.com/blog` khớp `example.com/blog/post-1` |
| Wildcard `*` chỉ dùng trong path | Được: `example.com/*`; sai: `*.example.com` |

- Sai định dạng → lỗi `400 invalid_request_error`.
- Admin có giới hạn domain trên Console → `allowed_domains` của request phải **nằm trong** danh sách đó.
- Bảo mật: chỉ dùng ký tự **ASCII** để tránh **homograph attack** (`аmazon.com` với `а` Cyrillic là domain khác).

## Cấu trúc response

API không chỉ trả câu trả lời cuối mà trả **chuỗi block** trong `content`, cho thấy Claude tìm gì và lấy thông tin từ đâu.

| Thành phần (class trong Python SDK) | `type` | Nội dung |
| --- | --- | --- |
| `TextBlock` | `text` | Lời Claude giải thích bước đang làm hoặc câu trả lời tổng hợp |
| `ServerToolUseBlock` | `server_tool_use` | **Search query** Claude tạo ra (`input.query`) |
| `WebSearchToolResultBlock` | `web_search_tool_result` | Khối bao toàn bộ kết quả của 1 lượt tìm (hoặc lỗi) |
| `WebSearchResultBlock` | `web_search_result` | **1 trang web** trong khối trên: `url`, `title`, `page_age`, `encrypted_content` |
| Citation | `web_search_result_location` | Nguồn dẫn: `cited_text` (đoạn được trích, tối đa 150 ký tự), `url`, `title`, `encrypted_index` |

- Citation **không phải block riêng trong `content`**: nó nằm trong mảng `citations` của text block.
- `web_search_result` **không có tóm tắt dạng đọc được**: nội dung trang nằm trong `encrypted_content`. Hội thoại nhiều lượt phải gửi lại **nguyên vẹn**, nếu không sẽ lỗi `400`.
- Lợi ích:
  - **Minh bạch** — theo dõi được query → kết quả → trích dẫn.
  - **Kiểm chứng** — hiển thị link / footnote để người dùng bấm vào kiểm tra; giảm rủi ro hallucination (không loại bỏ hoàn toàn).

## Hiển thị kết quả lên UI

| Dữ liệu | Cách render |
| --- | --- |
| Text block | **Nội dung chính** (Markdown / text) |
| `web_search_result` | **Danh sách nguồn (top sources)** ở đầu câu trả lời: link / thẻ nguồn, cho thấy Claude đã duyệt trang nào |
| `citations` | **Inline citation** ngay cạnh câu tương ứng |

- Mỗi citation nên hiện: **source domain**, **page title**, **URL**, **quoted text** (`cited_text`). Citation không có trường domain → tự tách từ `url`.
- Citation làm câu trả lời bị chia thành nhiều text block → **nối liền** khi render, đừng biến mỗi block thành một đoạn riêng.
- Trang có trong kết quả tìm kiếm **chưa chắc được trích dẫn** → phân biệt "nguồn đã tìm" với "nguồn được trích".
- `title`, `cited_text`, `url` lấy từ web bên ngoài → **escape / sanitize** trước khi render.
- Giá trị UX: thấy rõ **nguồn** của câu trả lời, đối chiếu nhanh với trang gốc → **tăng độ tin cậy**, giảm lo ngại hallucination (vẫn cần kiểm chứng).

## So sánh với các loại tool khác

| Loại tool | Schema | Code thực thi |
| --- | --- | --- |
| **[[Tool Use (Function Calling)\|Custom tool]]** (`set_reminder`, `get_weather`) | Tự viết đầy đủ JSON Schema | Bạn tự viết |
| **[[Text Editor Tool]]** | Dựng sẵn, chỉ khai báo `type` + `name` | Bạn tự viết code thao tác file |
| **Web Search Tool** | Dựng sẵn, chỉ khai báo (kèm tuỳ chọn) | **API của Claude xử lý toàn bộ** |

## Liên kết

- Thuộc nhóm: [[Claude Platform]]
- Là một dạng: [[Built-in Tools (Server Tools)]] (Anthropic tự thực thi)
- So sánh với: [[Text Editor Tool]], [[Client Tools]] (code của bạn thực thi)
- Custom tool và vòng lặp `tool_use` / `tool_result`: [[Tool Use (Function Calling)]], [[Vòng lặp Agent]]
