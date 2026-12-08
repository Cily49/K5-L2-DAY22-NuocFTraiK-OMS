# Báo cáo cá nhân Day 22 OMS

Lê Tiến Bình · 2A202603346

## Phần việc phụ trách

Gán OMS wb01–wb05 và Pose wb01, wb03, wb04, wb05. Xuất bộ XML before/after và chạy checker, compare, strip-metadata, verify-submission.

## Đóng góp và kiểm chéo

Đối chiếu OMS wb11, wb13 và Pose wb13. Ghi quyết định và bằng chứng vào review log.

Lượt gán đầu của phần A đã được thực hiện với hỗ trợ của Codex, dựa trên ảnh gốc và quy tắc trong `docs/GUIDELINE.md`. Nhãn được nhập vào CVAT và kiểm tra số lượng trên từng ảnh. Phần đối chiếu wb11 và wb13 đang chờ bản gán độc lập của nhóm.

## Bằng chứng

- CVAT OMS job #52 có 8 box trên 5 ảnh wb01–wb05. Hai box trẻ trên wb04 và wb05 có `can_review=true`.
- CVAT Pose job #56 có một skeleton trên wb01, hai trên wb03 và một trên wb04. Tọa độ các mốc khó thấy trên wb01 cần được kiểm lại vì ảnh tối.
- Trên wb05, tay cầm ghế trẻ che phần mặt và chưa xác định được mốc đầu ID 1–5 với đủ căn cứ. Giữ box OMS số 7 và để ca Pose mở trong review log.
- Checker chạy trên hai XML phần A ghi nhận 0 ERROR và 2 REVIEW, đều là `R_PENDING` do cờ `can_review` trên wb04 và wb05.
