# Báo cáo cá nhân Day 22 OMS

Chu Tuấn Ngọc · 2A202603234

## Phần việc phụ trách

| Task | Ảnh được giao | Việc cần làm |
|---|---|---|
| OMS, job 2 | wb06, wb07, wb08, wb09, wb10 | Gán box từ ảnh trống và điền thuộc tính theo guideline. |
| Pose, job 2 | wb08, wb09, wb13, wb20 | Kiểm phạm vi từng người. Gán skeleton 17 điểm cho người có ít nhất 6 điểm visible và ít nhất một mốc đầu visible hoặc occluded. Thuộc tính seat phải khớp box OMS. |

Tên ảnh đầy đủ theo mẫu `d22_wbXX.jpg`. Đã kiểm tên, kích thước và SHA-256 của cả chín ảnh liên quan theo [manifest ca chiều](../../qc/pack_manifest.jsonl). Số job tương ứng với cách chia theo tên ảnh trong đề. Xác nhận danh sách ảnh khi mở job trên CVAT.

## Đóng góp và kiểm chéo

- `d22_wb15.jpg` — đối chiếu OMS lượt đầu của Nam với lượt độc lập của Huyền.
- `d22_wb17.jpg` — đối chiếu OMS lượt đầu của Huyền với lượt độc lập của Nam.

Mở hai bản sau khi cả hai người đã export. So số box, lớp, ghế, tuổi, belt và phần hình nhìn thấy. Sau khi đối chiếu ảnh gốc, ghi vấn đề, quyết định, lý do và tên người kiểm vào review log của nhóm. Kết quả gán và review đang chờ thực hiện trên CVAT.

## Bằng chứng

Bổ sung tên ảnh và ID annotation từ CVAT, cùng dòng review log liên quan sau khi hoàn thành. Với ca pose chưa đủ phạm vi, ghi số điểm visible, trạng thái mốc đầu và lý do.
