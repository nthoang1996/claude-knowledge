---
tags:
  - claude/nen-tang
aliases:
  - Visual Prompting
  - Kỹ thuật prompt cho ảnh
up: "[[Vision (Xử lý hình ảnh)]]"
---

# Visual Prompting (Kỹ thuật prompt cho ảnh)

Nguyên tắc: **tối ưu prompt cho ảnh giống như cho text**. Prompt quá ngắn/chung chung → kết quả kém. Ví dụ chỉ hỏi *"Có bao nhiêu viên bi trong hũ?"* → dễ đoán mò, đếm sai vì thiếu quy trình.

```mermaid
graph TD
    VP["Visual Prompting"] --> S["Hướng dẫn chi tiết<br/>+ các bước phân tích"]
    VP --> F["One-shot / Multi-shot"]
    VP --> T["Chia nhỏ tác vụ"]
```

| Kỹ thuật | Cách làm |
| --- | --- |
| **Hướng dẫn chi tiết + các bước phân tích** | Chỉ ra quy trình quan sát thay vì đòi đáp án ngay — vd "quét trái → phải, chia ảnh 4 phần tư, liệt kê từng nhóm bi rồi mới cộng tổng" |
| **One-shot / Multi-shot** | Đưa trước 1 hoặc nhiều ví dụ mẫu (ảnh + cách phân tích + định dạng output chuẩn), rồi mới đưa ảnh chính |
| **Chia nhỏ tác vụ (Task decomposition)** | Ảnh nhiều chi tiết (biểu đồ, bảng, sơ đồ hệ thống) → chuỗi câu hỏi phụ nối tiếp, không bắt phân tích cả ảnh một lần |

## Ví dụ: quy trình từng bước (đếm bi)

Prompt ép Claude làm 2 giai đoạn:

1. **Đánh số từng viên bi** — cô lập, gán số cho từng đối tượng thay vì ước lượng tổng bằng mắt.
2. **Kiểm chứng chéo (verification)** — đếm lại theo thứ tự không gian cố định (từ góc dưới trái, quét từng hàng trái → phải), đối chiếu 2 kết quả để bắt lỗi sót/trùng.

→ Kết quả chính xác kèm xác nhận kiểm chứng (*"I count 12 marbles in this image"*).

- **Tách "nhận diện" khỏi "tổng hợp":** bắt liệt kê/đánh số trước khi kết luận → tăng rõ độ chính xác cho bài đếm, trích xuất chi tiết.
- **Self-verification:** thêm cách kiểm tra thứ hai → giảm "ảo giác đếm" (vật sát nhau, bị che khuất một phần).

## Ví dụ: One-shot với ảnh

Cung cấp một **mốc tham chiếu (reference point)** trước khi đưa yêu cầu thật:

1. **Ảnh mẫu + đáp án chuẩn (known example):** ảnh 1 kèm lời giải trong prompt — *"Ảnh này có đúng 11 viên bi, cách đếm chuẩn là..."*
2. **Ảnh mục tiêu (target image):** ảnh 2, yêu cầu làm bài tương tự.
3. **Kết quả:** Claude lấy ảnh mẫu làm mốc → đếm đúng 12 viên ở ảnh 2.

Hai lý do ví dụ mẫu hiệu quả:

- **Định hình quy chuẩn (set expectations):** cho biết mức chi tiết mong muốn — chỉ trả số lượng hay liệt kê cả vị trí.
- **Hiệu chỉnh thang đo (calibration):** "căn" lại thị giác theo ảnh thật (mật độ, ánh sáng, đổ bóng, kích thước tương quan giữa vật thể) thay vì suy đoán từ đầu.

## Liên kết

- Thuộc: [[Vision (Xử lý hình ảnh)]]
- Ứng dụng thực tế: [[Fire Risk Assessment (Ví dụ thực hành)]]
- Cùng nhóm Claude Platform: [[System Prompt]], [[Prompt Evaluation (Đánh giá câu lệnh)]]
