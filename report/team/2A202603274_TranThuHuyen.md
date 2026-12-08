# Báo cáo cá nhân Day 22 OMS

Trần Thu Huyền · 2A202603274

## Phần việc phụ trách

Sửa prelabel OMS wb16–wb20. Gán độc lập OMS wb11, wb13, wb15 và Pose wb13 trong task riêng.

## Đóng góp và kiểm chéo

Đối chiếu OMS và Pose wb08, Pose wb20. Tổng hợp tám mục QC từ cả nhóm.

Đã đối chiếu ảnh class-b và sửa prelabel trong job CVAT 7 với hỗ trợ của Codex. Số box tăng từ 10 lên 13 trên 5 ảnh. Checker chạy trên bản đọc lại từ CVAT báo 0 ERROR và 3 REVIEW. Ba mục `R_PENDING` tương ứng với cờ `can_review` trên box trẻ ở wb17, wb18 và wb20. Bản OMS gán riêng có 3 ảnh, 8 box và 0 ERROR. Kết quả đối chiếu wb11, wb13 và wb15 được ghi trong review log nhóm.

Với Pose `d22_wb13.jpg`, trẻ nằm ngửa trên ghế S3, vùng đầu tối và bị thành ghế che. Có hai vị trí cổ chân xác định được tương đối rõ, dưới ngưỡng sáu điểm visible. Chưa xác định được mốc đầu ID 1–5 đủ tin cậy. Bản độc lập và bản chính của Ngọc đều để ảnh không có skeleton. Bản nhóm giữ box trẻ trong OMS.

Đã đối chiếu bản chính của Ngọc, bản độc lập của Nam và JPEG cho OMS wb08, Pose wb08 và Pose wb20. Các quyết định đã được đưa vào [review log nhóm](../../qc/review_log.csv). Phiếu QC nhóm tổng hợp bằng chứng từ file QC của Ngọc và các báo cáo cá nhân của Bình, Nam.

## Bằng chứng

- `d22_wb19.jpg` — Ba lô đỏ ở S3 được đổi từ `person` sang `item` trong bản nháp. Box người ở S5, ID `f8fdc113c81e915b-b2`, được bổ sung `belt=not_fastened` vì phần vai–thân nhìn thấy không có dây chéo. Hai dây xanh trên vai là quai yếm.
- `d22_wb17.jpg`, `d22_wb18.jpg`, `d22_wb20.jpg` — Bản nháp bổ sung box trẻ với `can_review=true`. Trẻ ở S3 trên wb17 và wb18, ở S5 trên wb20.
- Job CVAT 7 lưu hai box ba lô đã sửa ở ID 348 (wb16) và 353 (wb19), box người lớn ở ID 354 (wb19), và ba box trẻ mới ở ID 357 (wb17), 358 (wb18), 359 (wb20). Bản đọc lại và kết quả checker nằm trong `work/huyen/cvat7-after.xml` và `work/huyen/cvat7-check/`.
- Export `Huyen_qc_day22.zip` có 17 box, 0 ERROR và 8 REVIEW. Đối chiếu ảnh và XML phát hiện 4 box trùng trên wb17, wb18 và wb20. Bản bàn giao `work/huyen/oms-huyen-qc.xml` có 13 box, 0 ERROR và 3 REVIEW do `can_review=true` trên ba box trẻ. ZIP gốc được giữ làm nguồn đối chiếu.

## Kết quả QC OMS wb16–wb20

| Mục QC | Kết quả trên bản bàn giao | Bằng chứng |
|---|---|---|
| 1. Đủ box người | yes | Giữ một box trẻ trên mỗi ảnh wb17, wb18 và wb20, cùng một box người lớn trên wb19. Đã bỏ ba box trẻ trùng. |
| 2. Đủ box ghế trẻ | yes | wb18 giữ box S5 đã chỉnh sát đường bao và bỏ box S5 cũ. Giữ ghế trống S5 trên wb16, wb17 và S3 trên wb20. |
| 3. Ghế đúng seat map | yes | Chỉnh box trẻ giữ lại trên wb20 từ S3 sang S5. Trẻ wb17 và wb18 ở S3. |
| 4. Tuổi và cờ review | yes | Ba người ngồi ghế trẻ được gán `age=child` và `can_review=true`. |
| 5. Dây an toàn | yes | Giữ `unknown` ở wb17 vì vùng thân tối. Dùng `not_fastened` ở wb18, wb19 và wb20 theo vùng vai–thân quan sát được. |
| 6. Đồ vật | yes | Ba lô ở wb16 và wb19 là `item` tại S3. |
| 7. Đường bao và occluded | yes | Giữ hình học người do Huyền chỉnh ở wb17, wb18, wb20. Giữ box ghế S5 do Huyền thu gọn ở wb18 và để `occluded=false` theo phần ghế nhìn thấy sau khi tăng sáng. |
| 8. Định dạng và thuộc tính | yes | XML CVAT for images 1.1 đọc được, đúng tên và kích thước 5 ảnh theo manifest. Bản bàn giao đã bỏ metadata và qua checker. |

QC trên đây áp dụng cho năm ảnh OMS của Huyền. Bản bàn giao đã được ghép vào OMS chung trong `exports/after/oms.xml`. Các kết luận của nhóm được ghi trong [phiếu QC](../../qc/qc_form.csv) và [review log](../../qc/review_log.csv).

## Kết quả đối chiếu hai lượt gán

- OMS `d22_wb08.jpg`: hai bản có cùng ba đối tượng. IoU giữa hai lượt là 0,925 cho trẻ S3, 0,960 cho người lớn S5 và 0,960 cho ghế trẻ S3. Giữ `can_review=true` của bản Ngọc cho trẻ. Đề xuất `belt=not_fastened` của bản Nam cho người lớn vì vùng vai–thân quan sát được không thấy dây chéo.
- Pose `d22_wb08.jpg`: hai bản có hai bộ 17 điểm. Ghép theo vị trí trên ảnh xác nhận trẻ ở S3 và người lớn ở S5 như bản Ngọc. Cả hai bản đều đặt hai cổ chân người lớn ID 16–17 là `outside`. Bản cuối bổ sung tai phải ảnh ID 4 cho cả hai người, giữ hông và gối theo bản Ngọc sau khi đối chiếu ảnh.
- Pose `d22_wb20.jpg`: cả hai bản có một bộ 17 điểm. Giữ seat S5 của bản Ngọc để khớp OMS đã QC. Bản cuối bổ sung tai trái ảnh ID 5, giữ ID 12 là `occluded` và giữ cổ chân theo ranh giới giày–ống quần trên bản chính.
- Pose `d22_wb13.jpg`: XML chính của Ngọc có ảnh với 0 skeleton, cùng kết quả với đề xuất scope độc lập của Huyền. Giữ box trẻ OMS và ghi bằng chứng vùng đầu thiếu sáng và quyết định scope vào review log.
