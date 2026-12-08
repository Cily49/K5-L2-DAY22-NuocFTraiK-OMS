# Báo cáo cá nhân Day 22 OMS

Ninh Hải Nam · 2A202603276

## Phần việc phụ trách

Đã sửa prelabel OMS trên năm ảnh `d22_wb11.jpg`–`d22_wb15.jpg` trong task riêng `nam-class-b-oms-fix-pre`.

Đã thực hiện lượt gán độc lập OMS trên `d22_wb08.jpg`, `d22_wb17.jpg` và Pose 17 điểm trên `d22_wb08.jpg`, `d22_wb20.jpg`, giữ các bản export riêng để reviewer đối chiếu.

## Đóng góp và kiểm chéo

Đối chiếu tên ảnh trong các bản export với manifest của gói class-b và bàn giao XML cho reviewer. Bản Pose đầu tiên thiếu skeleton ở `wb20`; đã bổ sung skeleton rồi export lại, đồng thời báo reviewer dùng bản mới thay bản cũ.

Chạy checker cho các bản riêng. OMS lượt đầu `wb11`–`wb15`: 11 box, 0 ERROR và 2 REVIEW (`R_CHILD_REVIEW_FLAG`) ở `wb13`, `wb15`. OMS độc lập `wb08`, `wb17`: 6 box, 0 ERROR và 2 REVIEW (`R_CHILD_REVIEW_FLAG`) ở `wb08`, `wb17`. Pose độc lập: 3 skeleton đủ 17 điểm trên `wb08` (2 skeleton) và `wb20` (1 skeleton), 0 ERROR và 0 REVIEW.

Reviewer cần đối chiếu các cờ `can_review` của nhãn trẻ trong hai bản OMS và chốt vào bản sau review.

## Bằng chứng

Các bản export đã bàn giao:

- `Nam_OMS_wb11-wb15.xml` — OMS lượt đầu, `wb11`–`wb15`.
- `Nam_OMS_independent.xml` — OMS độc lập, `wb08`, `wb17`.
- `Nam_Pose_independent.zip` — Pose độc lập, `wb08`, `wb20`; có 3 skeleton 17 điểm.

Các lượt checker được lưu tại `reports/nam_oms/`, `reports/nam_oms_independent/` và `reports/nam_pose_independent/`.

## Kết quả QC bàn giao cho Huyền

Người kiểm: Ninh Hải Nam. Các câu dưới đây phản ánh phần đã kiểm trong XML và checker; `N/A` nghĩa là chưa có kết quả kiểm ảnh đủ căn cứ để kết luận, không có nghĩa là đã xác nhận không có lỗi.

| Mục QC                                                         | Kết quả | Ảnh và bằng chứng                                                                                                                                                                                                                                                      | Lỗi đang mở                                                               |
| -------------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 1. Mọi person, kể cả trẻ, đã có box?                           | Yes     | Checker cấu trúc không phát hiện việc bỏ sót người; cần reviewer đối chiếu ảnh gốc.                                                                                                                                                                                    | Chưa xác nhận độ đầy đủ bằng mắt.                                         |
| 2. Mọi child_seat, kể cả ghế trống, đã có box?                 | Yes     | XML có các box `child_seat`; việc có bỏ sót ghế hay không cần đối chiếu ảnh.                                                                                                                                                                                           | Chưa xác nhận độ đầy đủ bằng mắt.                                         |
| 3. Seat đúng seat map, trùng ghế có lý do?                     | Yes     | Checker không báo `E_SEAT_LAYOUT`; XML dùng seat S3/S5 trong các bản OMS này.                                                                                                                                                                                          | Reviewer cần đối chiếu ảnh và vị trí hông.                                |
| 4. Age có căn cứ, ca nghi trẻ đã bật `can_review`?             | Yes     | `reports/nam_oms/issues.csv`: `R_CHILD_REVIEW_FLAG` ở `d22_wb13.jpg` và `d22_wb15.jpg`; XML lần đầu có box `person`, `seat=S3`, `age=child` ở wb13 và `person`, `seat=S5`, `age=child` ở wb15, cả hai `can_review=false`. Bản độc lập có cùng cảnh báo ở wb08 và wb17. | Đang mở: reviewer xác nhận tuổi và bật `can_review=true` nếu là trẻ.      |
| 5. Belt khớp bằng chứng nhìn thấy?                             | Yes     | Giá trị belt đã có trong XML, nhưng checker không thẩm định bằng chứng dây trên ảnh.                                                                                                                                                                                   | Reviewer cần kiểm bằng mắt.                                               |
| 6. Item đủ cỡ và không phải bộ phận xe?                        | Yes     | XML có nhãn `item` ở `d22_wb12.jpg` và `d22_wb13.jpg`; checker không xác nhận kích thước/tính chất vật bằng ảnh.                                                                                                                                                       | Reviewer cần kiểm hai ảnh và ghi review nếu vật dưới ngưỡng hoặc chưa rõ. |
| 7. Box ôm phần nhìn thấy, cờ occluded đúng?                    | N/A     | Checker schema không đánh giá chất lượng hình học/occlusion bằng mắt.                                                                                                                                                                                                  | Reviewer cần đối chiếu ảnh.                                               |
| 8. Đã lưu và export CVAT for images 1.1, không mất thuộc tính? | Yes     | Các XML export đọc và chuẩn hóa được; hai bản OMS có 0 ERROR cấu trúc, bản Pose có 0 ERROR.                                                                                                                                                                            | Không có lỗi định dạng đang mở theo checker.                              |

XML export không có ID riêng trên phần tử `<box>`. Vị trí box được chỉ bằng tên ảnh, nhãn, seat và cờ/cảnh báo tương ứng; không tạo ID thay thế.

## Đối chiếu khi ghép bản nhóm

Các mục đang mở trong bảng trên mô tả thời điểm Nam bàn giao. Review cuối đã bật cờ `can_review` cho trẻ wb13 và wb15, xác nhận item hộp giấy trên wb12 và wb13, và dùng `belt=unknown` cho người lớn wb12 và wb15 do vùng vai–hông không quan sát đủ. Các kết luận được ghi trong [phiếu QC](../../qc/qc_form.csv) và [review log](../../qc/review_log.csv).
