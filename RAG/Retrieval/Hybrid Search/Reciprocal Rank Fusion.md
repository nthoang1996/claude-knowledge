---
tags:
  - ai
  - llm
  - rag
aliases:
  - RRF
  - Reciprocal Rank Fusion
up: "[[Hybrid Search]]"
---

# Reciprocal Rank Fusion (RRF)

**RRF** gộp nhiều danh sách kết quả (vd. vector + BM25) thành **một bảng xếp hạng** chỉ dựa trên **thứ hạng** (rank), không dùng điểm thô → né được vấn đề **lệch thang điểm** (cosine bị chặn, BM25 không có giới hạn trên).

**Vì sao không dùng cách đơn giản hơn:**

- **Cộng điểm thô** — khác thang đo → một bên (thường BM25) áp đảo hoàn toàn bên kia.
- **Nối danh sách (`concat`)** — trùng lặp tài liệu, không phản ánh tài liệu nào được **cả hai** hệ thống đánh giá cao.
- **Rank** (`1, 2, 3…`) là "ngôn ngữ chung" so sánh được giữa mọi bộ tìm kiếm.

## Công thức

$$\text{RRF}(d) = \sum_{i} \frac{1}{k + \text{rank}_i(d)}$$

- $\text{rank}_i(d)$ — thứ hạng của tài liệu $d$ trong danh sách thứ $i$ (bắt đầu từ $1$). Không xuất hiện trong danh sách → không cộng điểm.
- $k$ — **hằng số làm mượt**, mặc định ≈ **60**: tránh hạng 1 áp đảo quá mức, giảm độ nhạy với chênh lệch ở các hạng thấp.

## Đặc điểm

- **Đứng cao ở cả hai danh sách** (vừa đúng ngữ cảnh, vừa khớp từ khóa) → tổng điểm cao, nổi lên đầu.
- **Chỉ top ở một bên** → vẫn có cơ hội lọt vào kết quả nếu không có ứng viên nào mạnh ở cả hai phía.
- **Không cần tinh chỉnh** như weighted sum → lựa chọn mặc định cho [[Hybrid Search]].
- **Chỉ có mặt ở một danh sách** → chỉ nhận thành phần điểm từ nhánh đó (vd. rank 1 ở BM25 → $\frac{1}{k+1}$).
- **Ảnh hưởng của $k$** — $k$ **lớn** (60): chênh lệch giữa các hạng "êm" → ưu tiên tài liệu có mặt ở **nhiều** danh sách; $k$ **nhỏ** (1): hạng 1 nổi bật hẳn so với các hạng dưới.
- **Chỉ gộp thứ hạng, không đọc sâu ngữ nghĩa** → cần đánh giá chính xác độ liên quan query–chunk thì thêm **reranker** (cross-encoder) sau RRF, trước LLM.

## Ví dụ tính tay: query `INC-2023-Q4-011`

Chọn $k = 1$ để chênh lệch giữa các hạng hiện rõ:

| Section | Rank Vector | Rank BM25 | Phép tính | RRF | Hạng cuối |
| --- | --- | --- | --- | --- | --- |
| **Section 2** | 1 | 2 | `1/2 + 1/3` | **0.833** | **1** |
| **Section 6** | 3 | 1 | `1/4 + 1/2` | **0.750** | 2 |
| **Section 7** | 2 | 3 | `1/3 + 1/4` | **0.583** | 3 |

- **Section 2** — cao **ổn định ở cả hai phía** → đứng đầu.
- **Section 6** — hạng 1 BM25 (khớp từ khóa mạnh) nhưng chỉ hạng 3 vector → thua Section 2.
- **Section 7** — nằm nhóm sau ở cả hai → cuối.

Với $k = 60$ (ví dụ trong [[Hybrid Search]]): chunk hạng 1 ở cả hai nhánh ≈ `1/61 + 1/61 ≈ 0.033`; chunk hạng 2 ở một nhánh, vắng ở nhánh kia ≈ `1/62 ≈ 0.016`.

## Lưu ý triển khai

- **ID nhất quán** — mỗi chunk cần khóa chung (`doc_id` / `chunk_id`) giữa các index để cộng điểm đúng tài liệu.
- **Lấy dư ứng viên** — mỗi nhánh lấy top **10–20** trước khi fuse, rồi mới cắt top-k cuối cho LLM → tránh mất ứng viên tốt chỉ vì đứng hạng 6 ở một phía.

## Liên kết

- Thuộc: [[Hybrid Search]]
- Nơi gọi RRF: [[Multi-Index Retriever]]
- Các nhánh được gộp: [[Semantic Search]], [[BM25]]
