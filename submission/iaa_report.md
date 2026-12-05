# Đồng thuận gán nhãn · Day 20 · C0622

## Bằng chứng hiện có

- Clip overlap `clip_086`, bản v0 xuất từ CVAT task 31, có 50 frame kích thước 1280 × 720 px.
- Có 2 track và 33 track-frame trên 33/50 frame có nhãn. Biển báo có 23 track-frame, vạch làn có 10 track-frame.
- SHA-256 của XML đã làm sạch là `20b100e016f67e7bd9bb5da71d26580e9719373b409ec9b4a208248069816d18`. [XML v0](cvat_export/v0/C0622_clip_086_ntnguyen03.xml)

## Kết quả IAA

| Vòng | Số bản gán độc lập có sẵn | F1 | Cohen’s kappa | Krippendorff α và CI 95% | ID switch / flicker giữa các bản |
|---|---:|---|---|---|---|
| v0 | 1 | N/A | N/A | N/A | N/A |
| v1 | 0 | N/A | N/A | N/A | N/A |

Bài làm cá nhân và chưa có người đối chiếu. Phép đo IAA cần ít nhất 2 bản gán độc lập trên cùng clip trong mỗi vòng, nên chưa có số liệu để so v0 với v1.

## Phân tích bất đồng

Chưa có ca bất đồng giữa hai người để đối chiếu. Lệnh `check_tracks` trả về 2 ứng viên tự kiểm trên bản v0:

- **QCV-21, track #0, f48**. Hộp biển báo dịch 37 px so với f47 và IoU dưới 0,1. Cần xem hai frame kề để phân biệt chuyển động camera với nhầm ID.
- **QCV-24, track #1, f4**. Vạch làn vắng từ f4 đến f14 rồi xuất hiện lại. Cần rà chuỗi frame để xác nhận lý do track gián đoạn và trạng thái che khuất.
