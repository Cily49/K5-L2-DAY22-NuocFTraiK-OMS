# Báo cáo cá nhân Day 22 OMS

Chu Tuấn Ngọc · 2A202603234

## Phần việc phụ trách

| Task | Ảnh được giao | Việc cần làm |
|---|---|---|
| OMS, job 2 | wb06, wb07, wb08, wb09, wb10 | Gán box từ ảnh trống và điền thuộc tính theo guideline. |
| Pose, job 2 | wb08, wb09, wb13, wb20 | Kiểm phạm vi từng người. Gán skeleton 17 điểm cho người có ít nhất 6 điểm visible và ít nhất một mốc đầu visible hoặc occluded. Thuộc tính seat phải khớp box OMS. |

Tên ảnh đầy đủ theo mẫu `d22_wbXX.jpg`. Hai task dùng chung ảnh wb08 và wb09, nên phần việc gồm bảy JPEG khác nhau. Tên, kích thước và SHA-256 đã được đối chiếu với [manifest ca chiều](../../qc/pack_manifest.jsonl).

## Đóng góp và kiểm chéo

- `d22_wb15.jpg` — đối chiếu OMS lượt đầu của Nam với lượt độc lập của Huyền.
- `d22_wb17.jpg` — đối chiếu OMS lượt đầu của Huyền với lượt độc lập của Nam.

Hai lượt OMS wb15 và wb17 đã được đối chiếu từ các XML bàn giao. Bản cuối giữ một box trẻ ở mỗi ảnh, bật `can_review`, dùng S5 cho trẻ wb15 và S3 cho trẻ wb17. Trẻ wb15 và wb17 giữ `belt=unknown` khi thiếu bằng chứng. [Review log nhóm](../../qc/review_log.csv)

## Bằng chứng

- Bản OMS gửi QC có 5 ảnh wb06–wb10, 8 box, 0 ERROR và một `R_PENDING` ở box trẻ wb08. Bản Pose gửi QC có 4 ảnh và 4 skeleton, checker không báo lỗi schema.
- wb08 có trẻ S3 và người lớn S5. Bản chung đổi belt người lớn thành `not_fastened`. wb09 giữ `unknown` do phần vai–hông không quan sát đủ.
- wb10 đã chỉnh mép dưới box túi S3 và thêm item tối ở S5. Review cuối ghi bổ sung các mốc tai nhìn rõ trên wb08, wb09 và wb20.
- wb13 giữ box trẻ S3 trong OMS. Ảnh Pose có 0 skeleton vì vùng đầu tối và bị che, chưa có đủ mốc đầu và số điểm visible.

Các kết luận cuối được tổng hợp từ XML và phiếu QC đã bàn giao, với hỗ trợ kiểm ảnh và checker của Codex.
