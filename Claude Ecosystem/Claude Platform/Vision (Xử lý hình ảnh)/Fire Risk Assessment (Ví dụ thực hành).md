---
tags:
  - claude/nen-tang
aliases:
  - Fire Risk Assessment
  - Đánh giá nguy cơ hỏa hoạn từ ảnh vệ tinh
up: "[[Vision (Xử lý hình ảnh)]]"
---

# Fire Risk Assessment (Ví dụ thực hành)

Ứng dụng thực tế kết hợp [[Vision (Xử lý hình ảnh)|Vision]] + prompt từng bước có cấu trúc (xem [[Visual Prompting]]): **công ty bảo hiểm nhà ở** dùng ảnh vệ tinh để sơ bộ chấm điểm nguy cơ cháy, bớt phải cử người khảo sát tận nơi.

- **Yếu tố cần nhận diện:** cây rậm sát nhà, đường vào khó cho xe cứu hỏa, cành cây trùm lên mái.
- **Không** hỏi chung chung *"Cho điểm nguy cơ cháy"* → chia thành chuỗi bước: nhận diện vật thể → đánh giá rủi ro → quy đổi điểm.

## Prompt 5 bước

```mermaid
graph LR
    S1["1. Xác định<br/>nhà chính"] --> S2["2. Cành cây<br/>trùm mái"] --> S3["3. Nguy cơ<br/>bắt lửa"] --> S4["4. Vùng đệm<br/>an toàn"] --> S5["5. Chấm điểm<br/>1–4"]
```

| Bước | Nội dung |
| --- | --- |
| **1. Residence identification** | Tìm nhà chính: mái lớn nhất, nối driveway, hình khối thông thường; phân biệt với gara, nhà kho, hồ bơi |
| **2. Tree overhang analysis** | Ước lượng % mái bị tán cây che (`0-25%`, `25-50%`, `50-75%`, `75%+`), ghi nhận vùng trùm dày |
| **3. Fire risk assessment** | Điểm dễ bắt tàn lửa (ember catch points), đường nhiên liệu liên tục tới nhà, gần ống khói/khe thông gió, "cầu nối" từ thực vật hoang dã |
| **4. Defensible space identification** | Tán cây có nối thành mảng liên tục quanh nhà? Có **fuel ladders** (bụi/cây thấp dẫn lửa từ đất → tán cao → mái)? |
| **5. Fire risk rating** | Gán điểm theo thang định sẵn (bên dưới) |

### Thang điểm

| Điểm | Mức | Tiêu chí |
| --- | --- | --- |
| 1 | Low | Không cành trùm mái, vùng đệm tốt |
| 2 | Moderate | Che < 25% mái, tán cây có khoảng tách |
| 3 | High | Che 25–50% mái, tán nối liền, nhiều điểm dễ tổn thương |
| 4 | Severe | Che > 50% mái, thực vật dày đặc sát nhà |

**Định dạng output:** mỗi bước 1–5 tóm tắt **một câu**, kết thúc bằng **điểm số** → dễ trích xuất/kiểm tra (có thể ép về JSON — xem [[Structured Output (Ép đầu ra JSON thuần)]]).

## Bài học

- Kỹ thuật prompt cho text **vẫn phát huy tối đa với ảnh**: prompt chi tiết, có cấu trúc, quy tắc output rõ → kết quả ổn định hơn hẳn một câu hỏi ngắn.
- **Giảm suy đoán nhảy cóc:** bắt xác định đúng nhà chính và mức che phủ *trước* khi chấm → điểm bám sát tiêu chí nghiệp vụ.

## Liên kết

- Thuộc: [[Vision (Xử lý hình ảnh)]]
- Kỹ thuật áp dụng: [[Visual Prompting]]
- Ví dụ thực hành khác: [[Weather Agent (Ví dụ thực hành)]], [[Line Counter Agent (Ví dụ thực hành)]]
