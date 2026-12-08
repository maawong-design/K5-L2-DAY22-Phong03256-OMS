# Day 22 OMS — Báo cáo nhóm

## Seat map và bộ dữ liệu

Đây là bài cá nhân của Mai Van Phong, MSSV `2A202603256`, lớp L2, ca chiều, gói `class-b-student`. Bộ dữ liệu gồm 20 ảnh OMS `d22_wb01.jpg`–`d22_wb20.jpg` và 8 ảnh có `pose_required=true`. Nguồn SVIRO, giấy phép CC BY-NC-SA 4.0; camera sau Renault Zoe. S1/S2 không quan sát được; S3 ở trái ảnh, S4 ở giữa, S5 ở phải.

## Before/after và ca khó

Task OMS 84 có 20 ảnh, 4 job; Pose 85 có 8 ảnh, 2 job. Sáu job này ở trạng thái completed. Export before lưu mốc ban đầu với 40 box OMS (20 `person`, 16 `child_seat`, 4 `item`) và 10 skeleton Pose trên đủ 8 ảnh yêu cầu. Sau review, bản OMS cuối gồm 41 box: 20 `person`, 19 `child_seat`, 2 `item`.

Đã tạo task lượt đối chiếu OMS 86 (`wb08`, `wb11`, `wb13`, `wb15`, `wb17`) và Pose 87 (`wb08`, `wb13`, `wb20`). CVAT lưu 14 rectangle OMS trên cả 5 frame và 4 skeleton Pose trên cả 3 frame; cả hai job 81 và 82 đã được đánh dấu completed. First pass đã được xem trước khi tạo lượt đối chiếu; lượt hai có hỗ trợ AI và không phải blind pass độc lập.

Export after ở `exports/after/`. Kiểm tra lại sau hiệu chỉnh: OMS 20 ảnh/41 box, 0 ERROR/9 REVIEW; Pose 8 ảnh/10 skeleton, 0 ERROR/0 REVIEW. Pose có skeleton trong cả 8 ảnh `pose_required`. Đã thêm box `child_seat` cho booster S3 ở `wb02`, sửa phân loại carrier/booster ở `wb10` và `wb19`, đổi belt thiếu bằng chứng ở `wb01` thành `unknown`, và mở rộng box người ở `wb17`. Annotation after đã được nhập vào task OMS 84; `exports/before/` giữ bản first pass trước review. REVIEW còn lại là cờ `can_review` hợp lệ cho trẻ, không phải lỗi schema.

## QC và điểm cần xử lý

Các overlay và checker đã được rà soát có hỗ trợ AI. Vật thể hai màu tại S3 trong `wb02` được xác định là booster và đã thêm box `child_seat`. Tuổi người ngồi bên trái trong `wb03` vẫn không thể xác định chắc chắn; giữ nhãn hiện có với `can_review=true`, ghi nhận là xác nhận bất định trong review log và đề xuất **HOLD** để Coach adjudicate. Lượt đối chiếu có hỗ trợ AI và không blind, nên không được tính là hai lượt độc lập hoàn toàn. Điểm C2 cũng cần Coach đối chiếu với gold của ca.

`oms_lab verify-submission` xác nhận định dạng export, schema annotation cuối, manifest, CSV và hồ sơ báo cáo. Lệnh này vẫn nhắc review thủ công độ phủ Pose, bằng chứng QC và báo cáo. Bộ đếm checker không chứng minh chất lượng hình học, không bỏ sót đối tượng hay đạt ngưỡng gold.

## Phân công và lệnh chạy lại

Thành viên duy nhất: Mai Van Phong (`2A202603256`), phụ trách OMS, Pose, lượt đối chiếu có hỗ trợ AI, review QC và báo cáo cá nhân. Không có thành viên khác để kiểm chéo. Manifest là `qc/pack_manifest.jsonl`; XML before/after nằm trong `exports/`; QC nằm trong `qc/`; báo cáo cá nhân là `report/team/2A202603256_MaiVanPhong.md`.

Các lệnh tự kiểm có thể chạy lại từ PowerShell ở gốc repo:

```powershell
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest qc/pack_manifest.jsonl --out work/before-final
.\.venv\Scripts\python.exe -m oms_lab check --input work/before-final --out reports/before-final --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest qc/pack_manifest.jsonl --out work/after-final
.\.venv\Scripts\python.exe -m oms_lab check --input work/after-final --out reports/after-final --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab compare --before reports/before-final --after reports/after-final --out reports/compare-final
.\.venv\Scripts\python.exe -m oms_lab strip-metadata
.\.venv\Scripts\python.exe -m oms_lab verify-submission
```

CVAT: [OMS 84](http://localhost:8080/tasks/84/jobs), [Pose 85](http://localhost:8080/tasks/85/jobs), [đối chiếu OMS 86](http://localhost:8080/tasks/86/jobs), [đối chiếu Pose 87](http://localhost:8080/tasks/87/jobs).
