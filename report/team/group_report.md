# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm NuocFTraiK, lớp L2, ca chiều. Gói class-b gồm 20 ảnh OMS, từ `d22_wb01.jpg` đến `d22_wb20.jpg`. Theo [manifest](../../qc/pack_manifest.jsonl), tám ảnh cần kiểm phạm vi pose là wb01, wb03, wb04, wb05, wb08, wb09, wb13 và wb20.

Camera Renault Zoe nhìn băng ghế sau. Seat map [zoe_rear_v1](../../config/seat_maps/zoe_rear.json) có S3 bên trái ảnh, S4 ở giữa và S5 bên phải ảnh. Xác định ghế theo vị trí hông trên bệ ghế. S1 và S2 nằm ngoài góc nhìn. Dữ liệu là ảnh render SVIRO / DFKI, giấy phép [CC BY-NC-SA 4.0](../../data/licenses/SVIRO.md).

## Before/after và ca khó

Đã ghép bốn XML CVAT 1.1 trong `exports/`. Mỗi bản OMS có 20 ảnh và mỗi bản Pose có 8 ảnh. Bản `before` lấy lượt đầu của Bình, bản gửi QC của Ngọc, OMS lượt đầu của Nam và bản sửa prelabel đầu tiên đã lưu trong job 7 của Huyền. Các mốc này là bản có sẵn trước khi tổng hợp review nhóm, ở từng thời điểm xuất khác nhau.

Bản `after` dùng bản đã review của Bình và bản bàn giao đã QC của Huyền. Phần Ngọc và Nam giữ hình học đã có, với các thay đổi OMS đã ghi trong review log: đổi belt người lớn wb08, giữ `unknown` cho người lớn wb12 và wb15 sau khi xem vùng bị che, cập nhật hai item wb10 và bật cờ review cho trẻ wb13 và wb15. Bản Pose bổ sung các mốc tai nhìn thấy trên wb08, wb09 và wb20, giữ seat khớp box OMS. Các ca khó và kết luận ghi trong review log.

Checker ghi nhận bản `before` có 40 box, 8 skeleton, 0 ERROR và 8 REVIEW. Bản `after` có 41 box, 8 skeleton, 0 ERROR và 8 REVIEW. Tám REVIEW bản sau đều là `R_PENDING` do cờ `can_review=true` trên các box trẻ. `verify-submission` đã kiểm tên và kích thước ảnh, cấu trúc CSV và schema bản sau thành công.

Ca wb08: hai lượt OMS đồng thuận về ba đối tượng. IoU giữa hai lượt lần lượt là 0,925 cho trẻ S3, 0,960 cho người lớn S5 và 0,960 cho ghế trẻ S3. Bản cuối giữ `can_review=true` cho trẻ và đổi belt người lớn thành `not_fastened` theo vùng vai–thân thấy được. Hai lượt Pose đều đánh dấu cổ chân người lớn ID 16–17 ngoài khung. Ca wb13: bản Pose chính có 0 skeleton. Huyền quan sát được khoảng hai vị trí cổ chân nhưng chưa xác định được mốc đầu ID 1–5 đủ tin cậy vì đầu trẻ tối và bị thành ghế che. Bản cuối giữ box trẻ trong OMS và ghi căn cứ để trống skeleton trong review log.

Checker trên prelabel khởi tạo ghi nhận 3 ERROR và 1 REVIEW. wb11 dùng S1 ngoài góc nhìn. wb12 và wb19 thiếu thuộc tính belt. wb14 có hai person cùng S3 và cần đối chiếu ảnh. Đây là kết quả kiểm prelabel của đề.

## QC và quyết định bàn giao

Nhóm tổng hợp [phiếu QC](../../qc/qc_form.csv) theo bản OMS và Pose sau review. Bằng chứng từ từng thành viên được đối chiếu với XML chung và [review log](../../qc/review_log.csv).

| Phần việc | Bằng chứng và cách xử lý |
|---|---|
| Bình · OMS wb01–wb05 và Pose được giao | Hai cảnh báo ở wb04 và wb05 là cờ `can_review`. wb01 có sáu điểm chi trên visible và mốc đầu ước lượng ở trạng thái occluded do khuôn mặt tối. wb05 có khoảng bốn mốc cổ tay và cổ chân đủ rõ, tay cầm che mặt và chưa đủ căn cứ cho mốc đầu. Giữ box OMS của trẻ wb05 và để ảnh Pose không có skeleton. [Báo cáo Bình](2A202603346_LeTienBinh.md) |
| Ngọc · OMS wb06–wb10 và Pose được giao | Bản gửi QC có 8 box OMS và 4 skeleton. Review cuối xác nhận người lớn wb08 không thấy dây chéo ở vùng quan sát được, còn trẻ wb08 và người lớn wb09 giữ `unknown` do vùng quan sát không đủ. Thêm item S5 và chỉnh mép dưới túi S3 ở wb10. Bổ sung các mốc tai nhìn rõ trên wb08, wb09 và wb20. [Báo cáo Ngọc](2A202603234_ChuTuanNgoc.md) |
| Nam · OMS wb11–wb15 và lượt gán độc lập | Bản OMS gốc có cảnh báo ở hai trẻ wb13 và wb15 do cờ `can_review` đang tắt. Bản chung đã bật cả hai cờ. Rà bằng mắt xác nhận hộp giấy ở S5 trên wb12 và wb13. Belt người lớn wb12 và wb15 dùng `unknown` vì vùng vai–hông không quan sát đủ. [Báo cáo Nam](2A202603276_NinhHaiNam.md#kết-quả-qc-bàn-giao-cho-huyền) |
| Huyền · OMS wb16–wb20 và review chéo | Bản chung dùng XML đã bỏ box trùng, giữ ghế trẻ S5 đã chỉnh trên wb18 và trẻ wb20 tại S5. Đối chiếu bản của Ngọc và Nam xác nhận seat của Pose wb08 và wb20, cùng trạng thái outside của hai cổ chân người lớn wb08. [Báo cáo Huyền](2A202603274_TranThuHuyen.md#kết-quả-qc-oms-wb16wb20) |

**Đề xuất Release ở bước bàn giao của nhóm.** Đã hoàn thành tám mục QC, ghi căn cứ cho các giá trị `belt=unknown`, mốc Pose ước lượng và hai ảnh chưa đủ phạm vi. `verify-submission` đã qua. Coach xác định tỷ lệ lỗi so với gold và quyết định chấm theo rubric. [Phiếu QC](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv)

## Phân công và lệnh chạy lại

Phạm vi phụ trách được ghi trong [TEAM.md](../../TEAM.md). Bảng dưới đây ghi các sản phẩm thực tế dùng để ghép bài nhóm. Tên thư mục là nơi nhóm lưu bản làm việc cục bộ.

| Thành viên | Nguồn bàn giao đã dùng | Đóng góp vào hồ sơ chung |
|---|---|---|
| Lê Tiến Bình | `work/binh/`: bốn XML `luot-dau` và `da-review`, cùng `review_log.csv`. | Bản trước và sau của OMS wb01–wb05 và Pose wb01, wb03, wb04, wb05. Bằng chứng về mốc khó trên wb01 và ca ngoài phạm vi wb05. Bình là đầu mối kiểm hồ sơ nộp. [Báo cáo Bình](2A202603346_LeTienBinh.md) |
| Trần Thu Huyền | `work/huyen/`: `Huyen_qc_day22.zip`, XML xử lý box trùng, XML OMS độc lập và ghi chú scope wb13. | OMS wb16–wb20. Gán độc lập OMS wb11, wb13, wb15. Đối chiếu OMS/Pose wb08, Pose wb20 và tổng hợp QC. Các mục ghi có hỗ trợ đối chiếu trong cột reviewer được tổng hợp từ ảnh, XML và báo cáo bàn giao. [Báo cáo Huyền](2A202603274_TranThuHuyen.md) |
| Chu Tuấn Ngọc | `work/ngoc/`: ZIP chứa hai XML gửi QC và tệp kết quả QC phần Ngọc. | OMS wb06–wb10 và Pose wb08, wb09, wb13, wb20. Bảng QC ghi bằng chứng cho từng mục và các ca cần rà thêm. So sánh OMS wb15, wb17 được ghi trong review log nhóm. [Báo cáo Ngọc](2A202603234_ChuTuanNgoc.md) |
| Ninh Hải Nam | `work/nam/`: `Nam_OMS_wb11-wb15.xml`, `Nam_OMS_independent.zip`, `Nam_Pose_independent.zip`. | OMS wb11–wb15, lượt độc lập OMS wb08, wb17 và Pose wb08, wb20. Báo cáo cá nhân cung cấp kết quả checker, đối chiếu manifest và tám mục QC tại thời điểm bàn giao. [Báo cáo Nam](2A202603276_NinhHaiNam.md) |

Chạy lại từ gốc repo với Python trong `.venv`. Manifest nộp kèm đủ để kiểm bốn XML.

```text
python -m oms_lab normalize --input exports/before --manifest qc/pack_manifest.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest qc/pack_manifest.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
