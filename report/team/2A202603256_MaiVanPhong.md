# Báo cáo cá nhân — Mai Van Phong

**MSSV:** `2A202603256`

**Lớp/ca:** L2, ca chiều

**Gói:** `class-b-student`

## Phần việc phụ trách

Thực hiện OMS trên 20 ảnh và Pose trên 8 ảnh theo manifest. Sáu job của first pass (task OMS 84 và Pose 85) đã completed. Các export before được lưu tại `exports/before/oms.xml` và `exports/before/pose.xml`.

Task đối chiếu được tạo riêng: OMS 86 có 5 ảnh/14 rectangle; Pose 87 có 3 ảnh/4 skeleton. Annotation đã được nạp vào CVAT và job 81, 82 đã được đánh dấu completed. Lượt đối chiếu có hỗ trợ AI và không blind vì first pass đã được xem trước đó. Không báo cáo đây là hai lượt độc lập hoàn toàn. Sau review, export after gồm 41 box OMS (20 person, 19 child_seat, 2 item); bản OMS after đã được nhập vào task 84, còn `exports/before/` giữ first pass.

## Đóng góp và kiểm chéo

Export after có 20 ảnh OMS, 41 box; 8 ảnh Pose, 10 skeleton, trong đó cả 8 ảnh Pose bắt buộc đều có skeleton và mỗi skeleton có 17 điểm. Checker sau hiệu chỉnh báo OMS 0 ERROR, 9 REVIEW; Pose 0 ERROR, 0 REVIEW. Đã thêm box booster S3 ở `wb02`, sửa phân loại ở `wb10`/`wb19`, đổi belt `wb01` sang `unknown` do thiếu bằng chứng, và sửa box người tại `wb17`.

Kiểm tra định dạng cuối xác nhận manifest, tên/kích thước ảnh, cấu trúc XML, schema annotation, QC CSV và sự hiện diện của báo cáo. Kết quả này không thay cho việc đánh giá trực quan completeness và pose. Bài làm cá nhân nên không có reviewer thành viên thứ hai; lượt đối chiếu có hỗ trợ AI và không blind.

## Bằng chứng

Vật thể ở S3 của `wb02` đã được adjudicate là booster và thêm box `child_seat`. Tuổi người bên trái trong `wb03` vẫn không đủ căn cứ; giữ `can_review=true`, ghi kết luận bất định trong review log, và đề xuất **HOLD** để Coach xem. Các pose có độ phủ cấu trúc 8/8 ảnh; kiểm tra bằng mắt và so sánh OMS với gold vẫn thuộc review chấm điểm. Lượt hai có hỗ trợ AI và không blind, nên không phải hai lượt độc lập hoàn toàn.

- Manifest: `qc/pack_manifest.jsonl`.
- Export before/after: `exports/before/` và `exports/after/`.
- Checker: `reports/before-oms/`, `reports/after-oms-final/`, `reports/before-pose/`, `reports/after-pose-final/`.
- QC: `qc/qc_form.csv`, `qc/review_log.csv`.
- CVAT: [OMS first pass](http://localhost:8080/tasks/84/jobs), [Pose first pass](http://localhost:8080/tasks/85/jobs), [OMS đối chiếu](http://localhost:8080/tasks/86/jobs), [Pose đối chiếu](http://localhost:8080/tasks/87/jobs).
