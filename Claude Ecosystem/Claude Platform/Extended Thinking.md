---
tags:
  - claude/nen-tang
aliases:
  - Extended Thinking
  - Suy luận mở rộng
  - Adaptive Thinking
up: "[[Claude Platform]]"
---

# Extended Thinking (Suy luận mở rộng)

## Vấn đề cần khắc phục

Khi bị yêu cầu trả lời ngay một câu hỏi nhiều bước logic, LLM có xu hướng **sinh token tiếp theo dựa trên xác suất tức thời** — dễ ra kết quả sai nhưng trình bày rất tự tin, vì mô hình không có "thời gian" lập kế hoạch trước khi trả lời.

**Extended Thinking** là cơ chế Claude tự sinh ra các **khối suy luận nội bộ (`thinking` block)** — phân tích, thử hướng giải, tự sửa lỗi — trước khi chốt câu trả lời cuối. Khác với chain-of-thought yêu cầu qua prompt, đây là tham số API chính thức, và các khối suy luận này **không bị ẩn** — trả về cùng response, đọc được song song với câu trả lời cuối.

> **Hình dung:** thinking giống **tờ giấy nháp** của AI — thay vì trả lời theo phản xạ đầu tiên, mô hình nháp trước: thử các hướng tiếp cận, tự kiểm tra lỗi, sắp xếp lập luận rồi mới viết đáp án chính thức.

```mermaid
graph LR
    A["Câu hỏi phức tạp"] --> B["Khối Thinking<br/>(suy luận nội bộ)"] --> C["Câu trả lời cuối"]
```

## Cấu trúc response & đánh đổi

Khi bật thinking, `content` của response không còn là một khối `text` duy nhất mà gồm 2 loại khối riêng:

1. **`thinking`** — phần nháp: phân tích, thử giả thuyết, tự kiểm tra lỗi.
2. **`text`** — câu trả lời cuối đã chốt, gửi cho người dùng.

| Lợi ích | Đánh đổi |
| --- | --- |
| **Suy luận tốt hơn** — chia nhỏ bài toán, phân tích kỹ từng yêu cầu trước khi kết luận | **Chi phí cao hơn** — thinking tokens tính như **output token**; bài càng khó càng nhiều token nháp |
| **Chính xác hơn** — tự đối chiếu, sửa lỗi ngay khi nháp, giảm sai sót vặt | **Độ trễ tăng** — phải xong chuỗi suy luận rồi mới bắt đầu sinh câu trả lời |
| **Minh bạch** — đọc được cách mô hình lập luận, dễ kiểm tra logic / tìm nguyên nhân khi kết quả sai | **Xử lý response phức tạp hơn** — backend phải duyệt mảng khối `thinking` + `text` thay vì lấy một chuỗi text, nhất là khi streaming (xem [[Response Streaming]]) |

## Bật qua API

Cách hiện hành (Fable 5 / Mythos 5 / Opus 5 / Sonnet 5 / Opus 4.6-4.8 / Sonnet 4.6): **adaptive thinking** — Claude tự quyết định *có* suy luận hay không và suy luận *bao lâu*, không cần chọn số token cố định:

```json
"thinking": { "type": "adaptive" }
```

- Trên **Fable 5/Mythos 5**: thinking luôn bật, không thể tắt — bỏ trống tham số `thinking` (hoặc gửi `adaptive`) là đủ; gửi `disabled` hay `budget_tokens` đều bị lỗi 400.
- Trên **Opus 5/Sonnet 5/4.6-4.8**: mặc định cũng chạy adaptive; có thể tắt bằng `{"type": "disabled"}` (Opus 5 chỉ chấp nhận tắt ở effort `high` trở xuống).
- **`budget_tokens` (ngân sách token cố định) đã lỗi thời** — cách cũ `thinking: {type: "enabled", budget_tokens: N}` chỉ còn hoạt động trên model cũ hơn 4.6; dùng model mới thì báo lỗi 400.
- Độ sâu suy luận giờ điều chỉnh qua **`output_config.effort`** (`low`→`max`) thay vì ngân sách token — xem thêm góc nhìn chi phí/model ở [[Model Tiers]].

### Cách cũ: `budget_tokens` (chỉ model trước 4.6)

> **Lưu ý:** chỉ để đọc hiểu code/tài liệu cũ — gửi `budget_tokens` lên model 4.6 trở về sau sẽ bị lỗi 400.

Ví dụ thêm tùy chọn thinking vào hàm helper `chat(...)`:

```python
def chat(messages, thinking=False, thinking_budget=1024):
    params = {...}
    if thinking:
        params["max_tokens"] = thinking_budget + 1000   # chừa chỗ cho khối text
        params["thinking"] = {"type": "enabled", "budget_tokens": thinking_budget}
    ...

chat(messages, thinking=True)   # budget 1024, max_tokens 2024
```

- `budget_tokens` **tối thiểu 1024**.
- `max_tokens` là trần **tổng** output (thinking + text) → **phải lớn hơn** `budget_tokens`, nếu không câu trả lời bị cắt.
- Bài toán lớn → tăng `thinking_budget` và giữ `max_tokens` lớn hơn tương ứng.

### Cấu hình `effort`

> **Gotcha:** `effort` nằm **bên trong** đối tượng `output_config`, không đặt cạnh khối `thinking`.

```json
"output_config": { "effort": "high" }
```

| Mức `effort` | Khi dùng |
| --- | --- |
| `low` | Suy luận ngắn gọn, ưu tiên tốc độ — tác vụ đơn giản, subagent phụ. |
| `medium` | Mức trung bình. |
| `high` | **Mặc định** — cân bằng độ sâu/chi phí, hợp lý cho hầu hết use case. |
| `xhigh` | Suy luận chuyên sâu — hợp nhất cho code/agentic phức tạp. |
| `max` | Tối đa khả năng tư duy — dùng khi độ chính xác quan trọng hơn chi phí. |

## Khi nào nên và không nên bật Extended Thinking

| NÊN dùng | KHÔNG NÊN dùng |
| --- | --- |
| Toán học/logic nhiều bước | Phân loại (classification) đơn giản |
| Debug code phức tạp | Trích xuất thông tin ngắn (extraction) |
| Phân tích văn bản pháp lý/quy chuẩn | Tạo văn bản/code mẫu cơ bản (boilerplate) |
| Bài toán cần cân nhắc đánh đổi giữa nhiều phương án | Tra cứu nhanh, dịch thuật đơn giản |
| Lập kế hoạch nhiều ràng buộc, phân tích dữ liệu chi tiết | Trò chuyện nhẹ (chit-chat) |

Bật thinking cho các tác vụ đơn giản chỉ **tăng độ trễ và chi phí** mà không nâng chất lượng đầu ra — vì vậy adaptive thinking (để Claude tự quyết định mức suy luận cần thiết) thường tốt hơn ép `effort` cao cho toàn bộ hệ thống.

### Quy trình quyết định: prompt trước, thinking sau

Nguyên tắc: **không bật thinking mặc định từ đầu** — chỉ dùng như bước nâng cấp khi prompt chuẩn đã chạm giới hạn.

```mermaid
graph LR
    A["1. Tối ưu prompt"] --> B["2. Đo accuracy bằng evals"]
    B --> C{"Đạt ngưỡng?"}
    C -- "Đạt" --> D["Giữ nguyên, không bật thinking"]
    C -- "Không đạt" --> E["3. Bật Extended Thinking"]
```

1. **Tối ưu prompt** — áp dụng đủ kỹ thuật prompt engineering: ví dụ minh họa (few-shot), cấu trúc đầu ra rõ ràng, chia bước trong prompt.
2. **Đo lường** — chạy [[Prompt Evaluation (Đánh giá câu lệnh)|Prompt Evaluation]] trên tập test ở chế độ thường: accuracy, tỷ lệ lỗi, chất lượng phản hồi.
3. **Bật thinking** — chỉ khi accuracy chưa đạt ngưỡng yêu cầu.

**Lý do:**

- **Tiết kiệm chi phí & độ trễ** — chế độ thường nhanh và rẻ hơn nhiều; prompt chuẩn đã đủ thì bật thinking là lãng phí.
- **Xác định đúng nguyên nhân** — prompt rõ ràng loại trừ khả năng sai do hướng dẫn mơ hồ, trước khi tốn tài nguyên cho "suy nghĩ".

## `display` — ẩn/hiện phần suy luận

Tham số `display` chỉ kiểm soát việc **có hiển thị lại** nội dung suy luận cho người dùng hay không — suy luận vẫn luôn xảy ra và vẫn bị tính phí như nhau, bất kể `display` là gì:

- `"summarized"` — trả về bản tóm tắt dễ đọc của quá trình suy luận.
- `"omitted"` (mặc định trên các model mới) — vẫn có khối `thinking` nhưng nội dung để trống.
- Chuỗi suy luận gốc (raw chain-of-thought) **không bao giờ** được trả về nguyên văn, kể cả khi chọn `summarized`.

## Gửi lại khối thinking khi tiếp tục hội thoại

Mỗi khối `thinking` mang một **`signature`** (chữ ký số mã hóa) để API xác thực:

```json
"content": [
  { "type": "thinking", "thinking": "Phân tích bài toán...", "signature": "EjQxMzU3OTEx..." },
  { "type": "text", "text": "A Guide to Recursion" }
]
```

**Mục đích của `signature`** — như "con dấu niêm phong" cho phần suy luận:

- **Xác thực tính nguyên bản** — sửa nội dung khối `thinking` là chữ ký mất hiệu lực ngay.
- **Chống tampering/jailbreak** — ngăn sửa "suy nghĩ" cũ trong chat history để dẫn dắt Claude sang hướng không an toàn ở lượt sau.
- **Giữ chuỗi suy luận trung thực** — mô hình không bị đánh lừa bởi dữ liệu nháp đã bị chỉnh sửa từ bên ngoài.

Khi tiếp tục hội thoại nhiều lượt (đặc biệt xen giữa các lượt gọi tool), phải gửi lại **nguyên vẹn, không chỉnh sửa** các khối thinking trước đó — kể cả khối có nội dung rỗng do `display: omitted`. Sửa hoặc bỏ khối thinking dễ gây lỗi 400 do sai thứ tự/signature.

- Khối thinking (loại thường) **không bị khoá theo model** — có thể tái sử dụng khi đổi model khác giữa các lượt. Riêng thinking của Fable 5/Mythos 5 là ngoại lệ: bị loại bỏ âm thầm khỏi prompt nếu replay sang model khác (không tính phí phần bị loại).

### `redacted_thinking` — suy luận bị mã hóa

Trên một số model cũ hơn, khi phần nháp chạm **bộ lọc an toàn nội bộ (safety flags)**, toàn bộ hoặc một phần khối thinking được thay bằng khối mã hóa:

```json
"content": [
  { "type": "redacted_thinking", "data": "gAAAAABm..." },
  { "type": "text", "text": "Câu trả lời chính thức vẫn hiển thị bình thường..." }
]
```

- **Vì sao xảy ra** — khi nháp, mô hình có thể thử các hướng đụng chính sách an toàn, dù câu trả lời cuối (`text`) hoàn toàn hợp lệ → hệ thống ẩn phần nháp để không lộ nội dung nhạy cảm ra client.
- **Vẫn phải gửi lại nguyên vẹn** trong `messages` ở lượt sau — trường `data` giữ nguyên suy luận dạng mã hóa, Claude giải mã được để **duy trì mạch logic/ngữ cảnh**; bỏ đi sẽ mất ngữ cảnh hoặc gây lỗi.
- **Kiểm thử chủ động** — Anthropic cung cấp một **trigger string** đặc biệt (tra trong docs chính thức); đưa vào prompt test thì API cố ý trả về khối `redacted_thinking` → dùng cho unit/integration test, đảm bảo app không crash, không đứt luồng streaming, không lỗi parse JSON khi gửi lại history — thay vì phải chờ gặp safety flag thật.

## Interleaved thinking (suy luận xen giữa các lượt gọi tool)

Khi Claude vừa cần gọi tool vừa cần suy luận nhiều bước (xem [[Tool Use (Function Calling)]], [[Vòng lặp Agent]]), **adaptive thinking tự động cho phép Claude suy luận xen kẽ giữa các lượt gọi tool** — không cần khai báo beta header riêng như cách cũ. Nhờ vậy Claude có thể "nghĩ lại" sau khi nhận `tool_result` trước khi quyết định bước tiếp theo, thay vì phải chốt toàn bộ kế hoạch ngay từ đầu.

### Ví dụ: lập kế hoạch road trip (cân nhắc thời tiết vs. thời gian di chuyển)

```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},   # phù hợp bài toán cần cân nhắc đánh đổi
    tools=[weather_tool],
    messages=[...],
)
```

- `max_tokens` phải đặt đủ lớn — tổng token tính **cả phần thinking lẫn phần trả lời**, đặt quá thấp dễ bị cắt giữa chừng.

`response.content` trả về tuần tự các khối theo đúng luồng suy luận → hành động → trả lời:

```mermaid
graph TD
    A["thinking<br/>Cần so sánh 2 điểm đến gần (vd: Monterey & Napa),<br/>phải tra thời tiết cả 2 nơi trước khi quyết định"] --> B["tool_use<br/>gọi get_weather('Monterey')<br/>và get_weather('Napa')"]
    B --> C["text<br/>lời khuyên cuối cùng cho người dùng,<br/>dựa trên suy luận + dữ liệu thời tiết vừa thu thập"]
```

Toàn bộ quá trình suy luận được công khai trong khối `thinking` — đọc được chính xác cách Claude cân nhắc rủi ro/phương án trước khi chốt câu trả lời, không phải hộp đen.

## Giá trị trong production

Khác biệt lớn nhất giữa agent thường và agent có bật Extended Thinking: agent thường kiểm tra thông tin rời rạc theo từng mục, còn agent có adaptive thinking **kết nối được dữ liệu xuyên suốt toàn bộ tài liệu** trước khi kết luận.

> **Ví dụ:** Compliance Review Agent (xem [[Tool Use (Function Calling)#Tích hợp vào hệ thống thực tế (Production)|ví dụ Compliance Agent]]) có thể phát hiện thông số tải trọng gió ở Mục 3 mâu thuẫn với quy chuẩn vật liệu ghi ở Mục 8 — hai chỗ cách xa nhau trong văn bản mà kiểm tra đơn lẻ từng mục sẽ bỏ sót.

## Recap

| Khái niệm | Ghi nhớ |
| --- | --- |
| Extended/Adaptive Thinking | Claude tự sinh khối `thinking` để suy luận trước khi trả lời, không bị ẩn khỏi response |
| Cấu trúc response | Mảng khối `thinking` + `text`; đánh đổi: tốn output token, trễ hơn, code xử lý phức tạp hơn |
| Bật | `thinking: {"type": "adaptive"}` — cách hiện hành, thay cho `budget_tokens` cũ |
| `budget_tokens` (cũ) | `{"type": "enabled", "budget_tokens": N}`, N ≥ 1024, `max_tokens` > N — chỉ model trước 4.6 |
| Điều chỉnh độ sâu | `output_config.effort` (`low`→`max`), **nằm trong `output_config`** — không phải ngân sách token |
| Use case | Dùng cho toán/logic nhiều bước, debug phức tạp, pháp lý, đánh đổi phương án — không dùng cho classification/extraction/boilerplate |
| Quy trình quyết định | Tối ưu prompt → đo bằng evals → chỉ bật thinking khi accuracy chưa đạt |
| `display` | Chỉ ẩn/hiện, không ảnh hưởng việc suy luận có xảy ra hay chi phí |
| `signature` | Chữ ký số "niêm phong" khối thinking, chống sửa đổi/jailbreak — bắt buộc gửi lại nguyên vẹn khi tiếp tục hội thoại |
| `redacted_thinking` | Khối thinking bị mã hoá (`data`) khi nội dung nháp chạm safety flags (model cũ); câu trả lời `text` vẫn bình thường, phải gửi lại nguyên vẹn để giữ ngữ cảnh; test bằng trigger string |
| Interleaved thinking | Suy luận xen giữa các lượt gọi tool — tự động khi dùng adaptive thinking |
| Giá trị production | Kết nối dữ liệu xuyên suốt tài liệu (vd: phát hiện xung đột logic giữa các mục xa nhau), thay vì kiểm tra rời rạc từng phần |

## Liên kết

- Thuộc nhóm: [[Claude Platform]]
- Điều chỉnh độ sâu suy luận theo tier/effort: [[Model Tiers]]
- Đo accuracy trước khi quyết định bật thinking: [[Prompt Evaluation (Đánh giá câu lệnh)]]
- Suy luận xen giữa các lượt gọi tool trong một agent: [[Tool Use (Function Calling)]], [[Vòng lặp Agent]]
- Chi tiết API đầy đủ (migration, betas cũ, các trường hợp đặc biệt theo model): skill `claude-api` khi cần tra cứu.
