# Checklist làm bài Day 28

Làm từ trên xuống. Khi hoàn thành một việc, đổi `[ ]` thành `[x]`. Các mốc phút tính từ lúc bắt đầu lab.

## CP01 · Chuẩn bị và chia vai | trước phút 10

- [x] Cả nhóm điền tên, MSSV, vai trò và mã nhóm vào [TEAM.md](TEAM.md). Nếu có 4 người, P3 kiêm điều phối.
- [x] Máy đang dùng có Python 3.14.6, đã chạy `python -m pip install -r requirements.txt` và kiểm tra import được NumPy 2.5.3 và evalkit. Các thành viên chạy lệnh này trên máy riêng khi cần.
- [x] Giải nén gói coach phát để `student_pack/` nằm cạnh `error_triage.html`. Chạy `python check_setup.py` và kiểm tra thông báo “Sẵn sàng.”
- [ ] Điều phối kiểm tra thành viên có quyền làm việc và coach đọc được repo theo phương án của lớp.

**Đã kiểm tra gói** · Đã giải nén student_pack.zip từ Downloads. Lệnh `python check_setup.py` trả về “Sẵn sàng.” Điều phối còn cần xác nhận quyền truy cập của thành viên và coach.

## CP02 · Đo lại kết quả v1 và v2 | P1 · phút 10–30

- [x] Sao chép [mẫu đo chỉ số](templates/metrics_repro.md) vào `ket-qua/metrics_repro.md`.
- [x] Chạy `python -m evalkit --metrics all --v1`, sau đó chạy `python -m evalkit --metrics all` cho v2.
- [x] Điền kết quả theo từng sequence và gộp cả 5. Ghi tử/mẫu cho recall và precision, số lần cho IDSW và Frag.
- [x] So với số công bố. Nếu lệch, ghi giao thức đã kiểm và phép thử giải thích chênh lệch.

## CP03 · Tìm nhóm dữ liệu suy giảm nhiều nhất | P1 · phút 30–45

Cao Quang Linh (P1) phụ trách. Codex thực hiện phần tính toán, đối chiếu và soạn [báo cáo CP03](ket-qua/slices.md).

- [x] Sao chép [mẫu cắt lát](templates/slices.md) vào `ket-qua/slices.md`. Chọn ít nhất 4 lát và dùng cùng điều kiện lọc cho v1 và v2.
- [x] Ghi recall v1/v2 và tử/mẫu cho từng lát. Đánh dấu các lát có mẫu số dưới 30.
- [x] Xét vị trí lỗi trong sequence và quanh khoảng đứt dữ liệu. Ghi lát giảm nhiều nhất và lát có recall thấp ở cả hai bản.

## CP04 · Chia và phân loại 40 episode | P2 + cả nhóm · phút 45–90

- [x] Đã tạo `ket-qua/sample40.json` cho mã `42` và đối chiếu với hàm lấy mẫu của [công cụ phân loại](error_triage.html). Đủ 40 episode duy nhất, cùng thứ tự.
- [x] Đã chia đủ 40 mục theo thứ tự trên mẫu chung. Điền tên và khoảng được giao vào bảng dưới.
- [x] Codex đã tạo bản phân loại sơ bộ cho 40/40 episode trong [triage.json](ket-qua/triage.json) từ số đo cục bộ. Đã kiểm đúng thứ tự mẫu, mã nguyên nhân hợp lệ và 40/40 bằng chứng có số.
- [x] Codex đã kiểm lại 40/40 mục ở ngưỡng IoU 0,5 và trong cửa sổ 2 frame trước/sau lỗi. Đã chạy hàm nhập của giao diện với trạng thái trống, nhập đủ 40/40 mục duy nhất và giữ nguyên bằng chứng có số.
- [ ] **Trước phút 90**, gửi `ket-qua/triage.json` và `ket-qua/sample40.json` qua kênh coach chỉ định.

| Vai | Tên | Khoảng episode | Phản biện mục | Codex đã gán | Codex đã kiểm tra thay | Báo cáo cá nhân | Exit ticket | LMS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P1 · Đánh giá | Cao Quang Linh | 01–08 | 09–13 | 8/8 | 5/5 | ☑ | ☐ | ☐ |
| P2 · Phân loại | Đặng Minh Quân | 09–16 | 17–21 | 8/8 | 5/5 | ☑ | ☐ | ☐ |
| P3 · Sửa nhãn | Đặng Quốc Thái | 17–24 | 25–29 | 8/8 | 5/5 | ☑ | ☐ | ☐ |
| P4 · Báo cáo | Nguyễn Tuấn Hưng | 25–32 | 33–37 | 8/8 | 5/5 | ☑ | ☐ | ☐ |
| P5 · Điều phối | Nguyễn Hải Đăng | 33–40 | 01–05 | 8/8 | 5/5 | ☑ | ☐ | ☐ |

Theo xác nhận của nhóm, coach đã cho phép trên lớp dùng lượt kiểm tra của Codex thay phần phản biện cá nhân. Codex thực hiện cả hai lượt. Tên trong bảng là thành viên được phân công ban đầu. Các khoảng đánh số theo thứ tự 1–40 trong mẫu mã 42.

## CP05 · Sửa nhãn và nộp lần duy nhất | P3 + trưởng nhóm · phút 90–110

- [x] Codex đối chiếu LiDAR thay nhóm. Đã chọn 1 thao tác xóa đoạn nhãn và ghi căn cứ theo số dòng trong [báo cáo nhóm](report/team/group_report.md).
- [x] Đã xuất [fixes.csv](ket-qua/fixes.csv). Hàm đọc CSV và kiểm tuần tự của thẻ 4 chấp nhận 1/1 thao tác.
- [ ] **Trước phút 110**, trưởng nhóm commit tệp trên nhánh nộp, tạo và push tag `fixes-d28`. Mở tag trên GitHub để kiểm tra đúng bản.

## CP06 · Viết báo cáo và chốt quyết định | P4 + từng người · phút 110–135

- [x] P4 điền [báo cáo nhóm một trang](report/team/group_report.md) bằng số tổng hợp. Ghi phát hiện, căn cứ sửa nhãn, khuyến nghị và giới hạn khi quy phần giảm recall cho từng nguyên nhân.
- [x] Tính recall có trọng số theo class bằng cùng bộ trọng số cho v1/v2. Ghi lý do chọn trọng số, tử/mẫu có trọng số và so với recall thường. Báo IDSW riêng.
- [x] Chốt Release, Hold hoặc Rework cùng điều kiện trong `ket-qua/decision.md`. Xuất 5 slide vào `ket-qua/present.pdf`.
- [x] Đủ 5 báo cáo theo [mẫu cá nhân](templates/individual_report.md). Codex soạn thay nhóm theo vai trò và số liệu đã kiểm. Tên trên từng tệp là người được phân công.

## CP07 · Chốt hồ sơ trên GitHub | trưởng nhóm · trước phút 135

- [ ] Đối chiếu đủ tệp T1–T6 theo [SUBMISSION.md](SUBMISSION.md). Kiểm danh sách đã stage bằng `git diff --cached --name-only`. Giữ gói dữ liệu, ảnh và nhãn đầu vào ngoài Git.
- [ ] Commit hồ sơ cuối trên cùng nhánh nộp, tạo và push tag `nop-d28`, rồi push nhánh nộp.
- [ ] Mở tag `nop-d28` trên GitHub, kiểm đủ hồ sơ nhóm, báo cáo từng người và quyền đọc của coach.

## CP08 · Trình bày và hoàn tất phần cá nhân | cả nhóm

- [ ] **Phút 135–175** · Trình bày bằng PDF đã nộp và trả lời chất vấn theo lịch lớp.
- [ ] **Phút 175–180** · Mỗi người trả lời 3 câu trong [mẫu exit ticket](templates/exit_ticket.md), gửi qua kênh coach chỉ định và đánh dấu ở bảng thành viên.
- [ ] **Theo hạn LMS** · Mỗi người nộp URL repo nhóm bằng tài khoản LMS của mình và đánh dấu ở bảng thành viên.
