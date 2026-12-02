---
tags:
  - ai
  - llm
  - rag
aliases:
  - Multi-Index Retriever
  - Unified Hybrid Search Pipeline
  - Retriever
up: "[[Hybrid Search]]"
---

# Multi-Index Retriever (Unified Hybrid Search Pipeline)

Kiến trúc **multi-index**: lớp **`Retriever`** làm **coordinator**, gom `VectorIndex` và `BM25Index` vào **một điểm truy cập duy nhất** → thay cho 2 bộ tìm kiếm rời rạc mà ứng dụng phải tự điều phối.

## Giao diện chung

Cả hai index expose cùng 2 thao tác:

| Method | `VectorIndex` | `BM25Index` |
| --- | --- | --- |
| `add_document(...)` | Tạo embedding, lưu vector | Tokenize, cập nhật thống kê tần suất / độ dài |
| `search(...)` | Trả danh sách kết quả kèm điểm / thứ hạng | Như bên trái |

→ `Retriever` gọi cùng một kiểu method trên cả hai, không cần logic riêng cho từng bên; tầng trên của RAG chỉ làm việc với `Retriever`.

## Luồng điều phối

```mermaid
graph LR
    Q["Query"] --> RT["Retriever"]
    RT --> V["VectorIndex.search"]
    RT --> B["BM25Index.search"]
    V --> F["RRF"]
    B --> F
    F --> O["Top-k → LLM"]
```

- **Nạp dữ liệu** — đẩy **cùng một chunk** vào cả 2 index → hai index luôn đồng bộ, map về cùng `doc_id` / `chunk_id`.
- **Tìm kiếm** — chuyển tiếp query tới cả 2 index → thu 2 danh sách ứng viên → hợp nhất bằng [[Reciprocal Rank Fusion]].
- **Ranking tự động** — không chọn thủ công lúc gọi semantic, lúc gọi BM25; mọi truy vấn đều qua cùng tầng fusion.

## Triển khai (Python)

Mẫu **Adapter / Wrapper**: `Retriever` chỉ phụ thuộc vào giao diện `SearchIndex` (`typing.Protocol`), không phụ thuộc cài đặt cụ thể → **không coupling chặt**.

```python
class SearchIndex(Protocol):
    def add_document(self, document: Dict[str, Any]) -> None: ...
    def add_documents(self, documents: List[Dict[str, Any]]) -> None: ...  # bulk, tránh rate limit
    def search(self, query: Any, k: int = 1) -> List[Tuple[Dict[str, Any], float]]: ...

class Retriever:
    def __init__(self, *indexes: SearchIndex):        # nhận số index tùy ý
        if len(indexes) == 0:
            raise ValueError("At least one index must be provided")
        self._indexes = list(indexes)

    def add_documents(self, documents):
        for index in self._indexes:                    # cùng chunk → mọi index
            index.add_documents(documents)

    def search(self, query_text: str, k: int = 1, k_rrf: int = 60):
        all_results = [ix.search(query_text, k=k * 5) for ix in self._indexes]  # lấy dư ×5

        doc_ranks = {}
        for idx, results in enumerate(all_results):
            for rank, (doc, _) in enumerate(results):  # bỏ điểm thô, chỉ giữ rank
                entry = doc_ranks.setdefault(id(doc), {
                    "doc": doc, "ranks": [float("inf")] * len(self._indexes)})
                entry["ranks"][idx] = rank + 1         # rank bắt đầu từ 1

        scored = [(e["doc"], sum(1 / (k_rrf + r) for r in e["ranks"] if r != float("inf")))
                  for e in doc_ranks.values()]
        scored.sort(key=lambda x: x[1], reverse=True)
        return scored[:k]
```

```python
retriever = Retriever(bm25_index, vector_index)
retriever.add_documents([{"content": chunk} for chunk in chunks])  # bulk → 1 lần gọi embedding API
retriever.search("What happened with INC-2023-Q4-011?", k=3)
```

**Lưu ý khi cài đặt:**

- **`rank + 1`** — `enumerate` bắt đầu từ 0, công thức [[Reciprocal Rank Fusion|RRF]] chuẩn tính hạng đầu là 1 (với `k_rrf = 60` lệch rất ít, nhưng nên đúng chuẩn).
- **Lấy dư ứng viên** — mỗi index trả `k * 5` kết quả; nếu mỗi index chỉ trả đúng `k` thì RRF thiếu ứng viên để so chéo.
- **Khóa gộp điểm** — `dict` không hashable → cần khóa ổn định. Notebook dùng `id(doc)` (chạy được vì **cùng một object dict** được đẩy vào cả 2 index); thực tế an toàn hơn là `doc["id"]` / `chunk_id`.
- **`k_rrf`** — hằng số làm mượt, mặc định `60`; tách biệt với `k` (số kết quả cuối).

## Lợi ích kiến trúc

- **Tầng ứng dụng gọn** — không tự điều phối 2 luồng, không tự xử lý xung đột kết quả.
- **Điểm neo mở rộng** — dễ gắn thêm **metadata filter** (nguồn, ngày, quyền truy cập) hoặc **reranker** trước khi đưa context vào LLM.
- **Dễ thay / thêm index** — đổi model embedding, đổi thư viện BM25, thêm index thứ 3 (`Retriever(a, b, c)`) mà không sửa logic điều phối hay RRF.
- **Focused & testable** — mỗi index lo đúng một cơ chế → unit test riêng, đo chất lượng từng nhánh, bật/tắt từng nhánh khi benchmark.
- **Low coupling** — đổi thuật toán / cách chấm điểm một index không làm vỡ index khác hay `Retriever`.
- **Thử nghiệm gia tăng** — thêm nhánh mới, so kết quả trước/sau khi gộp, chỉ giữ nhánh thực sự cải thiện context.

## Mở rộng thêm index

Mọi index tuân thủ "hợp đồng" `SearchIndex` (`add_document` / `search`) đều cắm được; RRF tự cộng dồn thêm danh sách xếp hạng mới.

| Loại index | Ý tưởng |
| --- | --- |
| **Exact-match / keyword** | Lọc / chấm điểm gắt theo từ khóa, regex, mã định danh, bộ lọc thuộc tính |
| **Graph-based** | Truy xuất theo quan hệ thực thể, knowledge graph, liên kết tham chiếu giữa tài liệu |
| **Domain-specific** | Tối ưu cho một miền: mã nguồn / tên hàm / mã lỗi, pháp lý, đa ngôn ngữ với tokenizer riêng |

**Lưu ý khi thêm nhiều index:**

- **ID chung càng quan trọng** — càng nhiều danh sách, khớp sai "cùng một chunk" càng làm lệch điểm RRF.
- **Latency & chi phí** — mỗi index thêm một lần query (nên chạy **song song**) và thêm chi phí lưu trữ / nạp dữ liệu.
- **Nhánh kém kéo cả hệ thống xuống** — index trả kết quả nhiễu hoặc lệch chuẩn chunk sẽ xáo trộn thứ hạng sau RRF → **test riêng từng nhánh** trước khi đưa vào luồng chính.

## Liên kết

- Thuộc: [[Hybrid Search]]
- Thuật toán gộp: [[Reciprocal Rank Fusion]]
- Các index thành phần: [[Vector Database]], [[BM25]]
- Embedding API: [[VoyageAI]]
