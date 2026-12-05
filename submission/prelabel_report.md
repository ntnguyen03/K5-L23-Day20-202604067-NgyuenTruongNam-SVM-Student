# Báo cáo pre-label

- Model: YOLO11x COCO, chạy local, lọc traffic light; ngưỡng 0.20; ghép box qua frame bằng IoU
- Pre-label: C0622_clip_084_model.xml (7 track)
- Đã sửa: C0622_clip_084_review.xml (6 track)
- Đã review: 7/7 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 0 (0%) | 7 (100%) | 6 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed gồm 6 track trong bản sửa không ghép được với bản pre-label. Ba biển báo nằm ngoài phạm vi lọc của thí nghiệm. Ba track đèn không có cặp đạt ngưỡng ghép.

> Lượt đo dùng đầu ra YOLO11x tạo tại máy cho Task 2. Ghi nhận ghép track bằng kịch bản cục bộ.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #0 | traffic_sign | f0–f49 | 50 |
| #1 | traffic_sign | f0–f49 | 50 |
| #2 | traffic_sign | f0–f49 | 50 |
| #3 | traffic_light | f0–f49 | 50 |
| #4 | traffic_light | f0–f49 | 50 |
| #5 | traffic_light | f0–f14 | 15 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| delete | 0 | — | traffic_light | — |
| delete | 1 | — | traffic_light | — |
| delete | 2 | — | traffic_light | — |
| delete | 3 | — | traffic_light | — |
| delete | 4 | — | traffic_light | — |
| delete | 5 | — | traffic_light | — |
| delete | 6 | — | traffic_light | — |

## Ba ca bổ sung

- Track #0 là biển tròn cấm trên clip_084 f49. Lượt pre-label chỉ lấy lớp đèn nên không gợi ý biển.
- Track #1 là biển xanh chỉ làn cạnh biển tròn ở f49. Đây cũng nằm ngoài lớp đã chạy.
- Track #3 là cụm đèn xanh phía trái ở f30. Model có dự đoán rời rạc, nhưng không có track tương ứng đạt ngưỡng ghép qua các frame.
