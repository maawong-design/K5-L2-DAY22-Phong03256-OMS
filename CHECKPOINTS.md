# Day 22 OMS — Trạng thái checkpoint

Trạng thái cập nhật sau khi hoàn thiện annotation và chạy kiểm tra gói. Bài cá nhân của Mai Van Phong, MSSV `2A202603256`, lớp L2 ca chiều.

## CP1 — Setup và calibration: hoàn thành

- Gói `class-b-student`, manifest 20 ảnh work và seat map S3/S4/S5 đã xác định.
- Task OMS 84 (20 ảnh, 4 job) và Pose 85 (8 ảnh, 2 job) đã tạo; các job first pass đều completed.

## CP2 — Gán nhãn: annotation hoàn thành, giới hạn cần nêu

- First pass đã export: OMS 20 ảnh/40 box; Pose 8 ảnh/10 skeleton.
- Task đối chiếu OMS 86 và Pose 87 đã gán nhãn, có export after. Job 81/82 đã được đánh dấu completed.
- Lượt đối chiếu có hỗ trợ AI và first pass đã được xem trước, vì vậy không phải lượt độc lập blind. Cần giữ giới hạn này trong báo cáo.

## CP3 — Review và export cuối: hồ sơ đã tạo, còn chờ xác nhận

- `exports/before/` và `exports/after/` có đủ bốn XML; metadata CVAT đã được strip.
- Checker cuối: OMS 20 ảnh/41 box, 0 ERROR/9 REVIEW; Pose 8 ảnh/10 skeleton, 0 ERROR/0 REVIEW. Pose có skeleton trên đủ 8/8 ảnh bắt buộc.
- Phiếu QC đủ 8 dòng; review log có 20 mục, 0 `open`. Booster S3 ở `wb02` đã được gán box `child_seat`; tuổi người bên trái ở `wb03` được ghi nhận là bất định với `can_review=true`.
- `verify-submission` xác nhận format và schema nhưng vẫn yêu cầu review bằng mắt. Quyết định đề xuất là HOLD cho Coach adjudicate tuổi `wb03`; lượt hai có AI hỗ trợ và không blind, điểm OMS cần đối chiếu gold.

## CP4 — Bàn giao

- Hồ sơ local đã qua kiểm tra format/schema. Đây là gói bàn giao với quyết định đề xuất HOLD, không phải kết luận pass.
- Theo [SUBMISSION.md](SUBMISSION.md), cần có tag public `day22-submission` và gửi URL fork cùng SHA trên LMS bằng tài khoản sinh viên. Coach quyết định C2 theo gold và adjudicate ca `wb03`; các kết quả này không thể xác nhận từ repo local.
