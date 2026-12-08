# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm NuocFTraiK, lớp L2, ca chiều. Gói class-b gồm 20 ảnh OMS, từ `d22_wb01.jpg` đến `d22_wb20.jpg`. Theo [manifest](../../qc/pack_manifest.jsonl), tám ảnh cần kiểm phạm vi pose là wb01, wb03, wb04, wb05, wb08, wb09, wb13 và wb20.

Camera Renault Zoe nhìn băng ghế sau. Seat map [zoe_rear_v1](../../config/seat_maps/zoe_rear.json) có S3 bên trái ảnh, S4 ở giữa và S5 bên phải ảnh. Xác định ghế theo vị trí hông trên bệ ghế. S1 và S2 nằm ngoài góc nhìn. Dữ liệu là ảnh render SVIRO / DFKI, giấy phép [CC BY-NC-SA 4.0](../../data/licenses/SVIRO.md).

## Before/after và ca khó

Chờ bản gán đầu, bản gán độc lập và bản sau review. Ghi tên ảnh, ID annotation, bất đồng, bằng chứng trên ảnh và cách reviewer xử lý. Với ca pose chưa đủ scope, ghi số điểm visible và trạng thái mốc đầu.

Checker trên prelabel khởi tạo ghi nhận 3 ERROR và 1 REVIEW. wb11 dùng S1 ngoài góc nhìn. wb12 và wb19 thiếu thuộc tính belt. wb14 có hai person cùng S3 và cần đối chiếu ảnh. Đây là kết quả kiểm prelabel của đề.

## QC và quyết định bàn giao

Chờ phiếu QC, review log và kết quả checker của ảnh bài làm để chốt quyết định. Preflight của starter báo `OFFLINE_READY`.

## Phân công và lệnh chạy lại

Phạm vi gán, lượt gán độc lập và người review từng ảnh được ghi trong [TEAM.md](../../TEAM.md). Bình phụ trách xuất và kiểm bài nộp. Huyền tổng hợp phiếu QC. Kết quả thực hiện sẽ được bổ sung trong báo cáo cá nhân. Chạy từ gốc repo với Python trong `.venv` sau khi cài gói của ca và lưu đủ bốn XML.

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
