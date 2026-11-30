---
tags:
  - ai
  - llm
  - rag
aliases:
  - RAG
  - Retrieval Augmented Generation
---

# RAG (Retrieval Augmented Generation)

**RAG** là kỹ thuật giúp mô hình AI làm việc với tài liệu lớn (sách, tài liệu kỹ thuật, specification, kho kiến thức): thay vì nhồi tất cả vào prompt, chỉ **truy xuất** các đoạn liên quan đến câu hỏi rồi đưa vào prompt.

## Vấn đề khi nhồi toàn bộ tài liệu vào prompt

Ví dụ: báo cáo tài chính 800 trang, cần hỏi về rủi ro của doanh nghiệp (mục *Risk Factors*). Cách đơn giản nhất là trích toàn bộ văn bản đưa vào prompt:

```text
Answer the user's question about the financial document.

<user_question>
{user_question}
</user_question>

<financial_document>
{financial_document}
</financial_document>
```

- **Giới hạn cứng** — vượt **context window** thì request thất bại.
- **Kém hiệu quả** — ngữ cảnh dài, nhiều nhiễu làm **loãng sự chú ý**, dễ bỏ sót chi tiết.
- **Tốn chi phí** — rất nhiều input token mỗi lượt gọi, dù câu hỏi chỉ liên quan vài trang.
- **Độ trễ cao** — xử lý đầu vào lâu hơn.

## Cách hoạt động

1. **[[Chunking]]** *(tiền xử lý — preprocessing)* — chia tài liệu lớn thành các đoạn nhỏ (**chunk**) theo cấu trúc hoặc kích thước phù hợp để lập chỉ mục và tìm kiếm.
2. **[[Retrieval]]** *(khi có câu hỏi)* — tìm các chunk **liên quan nhất** (vd. hỏi *"What risks does this company face?"* → lấy các chunk thuộc mục *Risk Factors*).
3. **Generation** *(khi có câu hỏi)* — chỉ đưa các chunk đó vào prompt để mô hình sinh câu trả lời.

```mermaid
graph LR
    D["Tài liệu lớn"] --> C["Chia chunk<br/>+ lập chỉ mục"]
    C --> R["Truy xuất chunk<br/>liên quan nhất"]
    Q["Câu hỏi"] --> R
    R --> P["Prompt<br/>(câu hỏi + chunk)"]
    Q --> P
    P --> A["Mô hình sinh<br/>câu trả lời"]
```

Luồng chi tiết từ đầu đến cuối (indexing và query, gồm cả bước embedding): [[RAG Pipeline]].

## So sánh: nhồi toàn bộ vs. RAG

| Tiêu chí | Nhồi toàn bộ | RAG |
| --- | --- | --- |
| Dữ liệu gửi đi | Toàn bộ tài liệu | Chỉ các chunk liên quan nhất |
| Chi phí & độ trễ | Cao, chậm | Thấp hơn, nhanh hơn đáng kể |
| Độ tập trung ngữ cảnh | Dễ loãng với tài liệu dài | Tập trung đúng phần liên quan |
| Độ phức tạp | Đơn giản lúc đầu | **Đánh đổi**: cần thêm bước chunking và tìm kiếm/truy xuất phù hợp |

## Lợi ích khi xây ứng dụng / AI agent

- **Tập trung hơn** — ngữ cảnh gọn, sát câu hỏi giúp mô hình đọc và tổng hợp chính xác hơn.
- **Mở rộng với tài liệu rất lớn** — truy xuất từng phần theo nhu cầu nên xử lý được tài liệu hàng trăm, hàng nghìn trang mà không phải nhét cả vào một prompt.
- **Làm việc với nhiều tài liệu** — gom các đoạn liên quan nằm rải rác ở nhiều tài liệu để trả lời câu hỏi tổng hợp.
- **Rẻ và nhanh hơn** — prompt nhỏ, ít input token mỗi lượt gọi API.
- **Dễ cập nhật kiến thức** — tài liệu thay đổi hoặc bổ sung thì chỉ cần cập nhật kho dữ liệu truy xuất, **không phải huấn luyện lại** mô hình.
- **Giảm suy đoán sai** — câu trả lời bám sát các đoạn tài liệu thực tế được truy xuất.

## Thách thức

- **Phải tiền xử lý** — không dùng ngay tài liệu thô: cần chia chunk, có thể làm sạch, gắn **metadata**. Tài liệu cập nhật thì phải xử lý lại các đoạn thay đổi.
- **Cần cơ chế tìm kiếm** — chỉ mục/thuật toán để xếp hạng chunk: **keyword search**, **semantic (vector) search**, hoặc **hybrid** (xem [[Retrieval]]). Truy xuất sai đoạn thì câu trả lời kém chính xác.
- **Chunk có thể thiếu ngữ cảnh** — mất tiêu đề mục, định nghĩa thuật ngữ/biến ở đoạn trước, bảng hay chú thích liên quan → mô hình hiểu sai hoặc không đủ dữ liệu để kết luận.
- **Nhiều cách chia chunk** — không có công thức chung, xem [[Chunking]].

## Khi nào dùng

**Đánh đổi cốt lõi:** đơn giản ↔ khả năng mở rộng và hiệu quả vận hành. RAG tốn công thiết kế (chia chunk, đánh chỉ mục, tìm kiếm, giữ ngữ cảnh), đổi lại xử lý được tập tài liệu lớn, mỗi lượt hỏi rẻ và nhanh hơn.

**RAG đáng giá khi:**

- Tài liệu **rất lớn** — vượt ngưỡng hợp lý hoặc giới hạn context của một prompt, **prompt stuffing** không còn khả thi.
- **Nhiều tài liệu/nguồn** cần truy xuất, tổng hợp.
- Hệ thống **chạy thường xuyên** — gửi lặp lại ngữ cảnh không liên quan gây tốn kém, chậm.

**Quy tắc quyết định:** lợi ích có lớn hơn công **triển khai và bảo trì** không?

| Tình huống | Lựa chọn |
| --- | --- |
| Tài liệu nhỏ, ít thay đổi, hiếm khi truy vấn | Nhồi thẳng vào prompt / xử lý đơn giản có thể đủ |
| Tài liệu lớn, nhiều nguồn, cập nhật liên tục, cần tối ưu chi phí/tốc độ | RAG |

Trong hệ thống tool/agent, RAG có thể đóng vai **công cụ tra cứu tài liệu nội bộ**; chọn công cụ theo loại dữ liệu câu hỏi cần:

| Nhu cầu | Công cụ |
| --- | --- |
| Tra cứu kho tài liệu nội bộ | RAG |
| Đọc/sửa file trực tiếp | [[Text Editor Tool]] |
| Tìm thông tin trên mạng | [[Web Search Tool]] |

## Liên kết

- Toàn bộ luồng end-to-end: [[RAG Pipeline]]
- Chi tiết các cách chia chunk: [[Chunking]]
- Tìm và chọn chunk liên quan: [[Retrieval]]
- Bù đắp hạn chế context window, knowledge cutoff, hallucination: [[Generative AI và LLM]]
- Ứng dụng khi xây agent: [[AI Agent]]
- Cùng nguyên lý "chỉ nạp khi cần": [[Context Management#1. Just-in-time context (design pattern)|Just-in-time context]]
- Embeddings cho tìm kiếm ngữ nghĩa: [[Semantic Search]]
