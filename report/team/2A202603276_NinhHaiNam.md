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
