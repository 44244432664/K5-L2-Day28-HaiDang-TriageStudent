# Checklist làm bài Day 28

Làm từ trên xuống. Khi hoàn thành một việc, đổi `[ ]` thành `[x]`. Các mốc phút tính từ lúc bắt đầu lab.

## CP01 · Chuẩn bị và chia vai | trước phút 10

- [x] Cả nhóm điền tên, MSSV, vai trò và mã nhóm vào [TEAM.md](TEAM.md). Nếu có 4 người, P3 kiêm điều phối.
- [x] Môi trường local `.venv` dùng Python 3.10.11 và NumPy 2.2.6. Đã chạy `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`, import được evalkit và `pip check` không báo phụ thuộc lỗi. Các thành viên cài phụ thuộc trên máy riêng khi cần.
- [x] Giải nén gói coach phát để `student_pack/` nằm cạnh `error_triage.html`. Chạy `python check_setup.py` và kiểm tra thông báo “Sẵn sàng.”
- [ ] Điều phối kiểm tra thành viên có quyền làm việc và coach đọc được repo theo phương án của lớp.

**Đã kiểm tra gói** · Đã giải nén `student_pack.zip` có sẵn ở gốc repo vào `student_pack/`. Lệnh `.\.venv\Scripts\python.exe check_setup.py` trả về “Sẵn sàng.” Điều phối còn cần xác nhận quyền truy cập của thành viên và coach.

## CP02 · Đo lại kết quả v1 và v2 | P1 · phút 10–30

- [x] Sao chép [mẫu đo chỉ số](templates/metrics_repro.md) vào `ket-qua/metrics_repro.md`.
- [x] Chạy `python -m evalkit --metrics all --v1`, sau đó chạy `python -m evalkit --metrics all` cho v2.
- [x] Điền kết quả theo từng sequence và gộp cả 5. Ghi tử/mẫu cho recall và precision, số lần cho IDSW và Frag.
- [x] So với số công bố. Nếu lệch, ghi giao thức đã kiểm và phép thử giải thích chênh lệch.
- [x] Đo lại v1/v2 trong `.venv` ở IoU 0,3 và 0,5. Ghi kết quả kiểm độ nhạy trong [metrics_repro.md](ket-qua/metrics_repro.md); kết luận v2 suy giảm giữ nguyên ở cả hai ngưỡng.

## CP03 · Tìm nhóm dữ liệu suy giảm nhiều nhất | P1 · phút 30–45

Cao Quang Linh (P1) phụ trách. Codex thực hiện phần tính toán, đối chiếu và soạn [báo cáo CP03](ket-qua/slices.md).

- [x] Sao chép [mẫu cắt lát](templates/slices.md) vào `ket-qua/slices.md`. Chọn ít nhất 4 lát và dùng cùng điều kiện lọc cho v1 và v2.
- [x] Ghi recall v1/v2 và tử/mẫu cho từng lát. Đánh dấu các lát có mẫu số dưới 30.
- [x] Xét vị trí lỗi trong sequence và quanh khoảng đứt dữ liệu. Ghi lát giảm nhiều nhất và lát có recall thấp ở cả hai bản.
- [x] Đối chiếu lại 17/17 dòng trong bảng lát và số frame có nhiều track cùng bị bỏ sót gần/xa khoảng đứt; các số đếm khớp báo cáo.

## CP04 · Chia và phân loại 40 episode | P2 + cả nhóm · phút 45–90

- [x] Đã tạo `ket-qua/sample40.json` cho mã `42` và đối chiếu với hàm lấy mẫu của [công cụ phân loại](error_triage.html). Đủ 40 episode duy nhất, cùng thứ tự.
- [x] Đã chia đủ 40 mục theo thứ tự trên mẫu chung. Điền tên và khoảng được giao vào bảng dưới.
- [x] Codex đã tạo bản phân loại sơ bộ cho 40/40 episode trong [triage.json](ket-qua/triage.json) từ số đo cục bộ. Đã kiểm đúng thứ tự mẫu, mã nguyên nhân hợp lệ và 40/40 bằng chứng có số.
- [x] Codex đã kiểm lại 40/40 mục ở ngưỡng IoU 0,5 và trong cửa sổ 2 frame trước/sau lỗi. Đã chạy hàm nhập của giao diện với trạng thái trống, nhập đủ 40/40 mục duy nhất và giữ nguyên bằng chứng có số.
- [x] Lượt kiểm local đối chiếu mẫu mã `42` với cả evalkit và hàm lấy mẫu của giao diện: đủ 40 mục, đúng thứ tự. Hàm nhập nhận 40/40 mục, giữ nguyên mã và bằng chứng; cả 40 bằng chứng có số. Đây là kiểm tính nhất quán và định dạng, chưa phải điểm chấm độ đúng nguyên nhân.
- [ ] **Trước phút 90**, gửi `ket-qua/triage.json` và `ket-qua/sample40.json` qua kênh coach chỉ định.

| Vai | Tên | Khoảng episode | Phản biện mục | Codex đã gán | Codex đã kiểm tra thay | Báo cáo cá nhân | Exit ticket (soạn/gửi) | LMS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P1 · Đánh giá | Cao Quang Linh | 01–08 | 09–13 | 8/8 | 5/5 | ☑ | ☑ / ☐ | ☐ |
| P2 · Phân loại | Đặng Minh Quân | 09–16 | 17–21 | 8/8 | 5/5 | ☑ | ☑ / ☐ | ☐ |
| P3 · Sửa nhãn | Đặng Quốc Thái | 17–24 | 25–29 | 8/8 | 5/5 | ☑ | ☑ / ☐ | ☐ |
| P4 · Báo cáo | Nguyễn Tuấn Hưng | 25–32 | 33–37 | 8/8 | 5/5 | ☑ | ☑ / ☐ | ☐ |
| P5 · Điều phối | Nguyễn Hải Đăng | 33–40 | 01–05 | 8/8 | 5/5 | ☑ | ☑ / ☐ | ☐ |

Theo xác nhận của nhóm, coach đã cho phép trên lớp dùng lượt kiểm tra của Codex thay phần phản biện cá nhân. Codex thực hiện cả hai lượt. Tên trong bảng là thành viên được phân công ban đầu. Các khoảng đánh số theo thứ tự 1–40 trong mẫu mã 42.

## CP05 · Sửa nhãn và nộp lần duy nhất | P3 + trưởng nhóm · phút 90–110

- [x] Codex đối chiếu LiDAR thay nhóm. Đã chọn 1 thao tác xóa đoạn nhãn và ghi căn cứ theo số dòng trong [báo cáo nhóm](report/team/group_report.md).
- [x] Đã xuất [fixes.csv](ket-qua/fixes.csv). Hàm đọc CSV và kiểm tuần tự của thẻ 4 chấp nhận 1/1 thao tác.
- [x] Đã chạy lại bộ đọc và kiểm tuần tự của giao diện trên tệp hiện có: hợp lệ 1/1 dòng. Năm hộp bị tác động đều có 0 điểm LiDAR và cách xe dưới 30 m; giả thuyết che khuất và mức cải thiện chất lượng nhãn vẫn chờ xác minh/chấm. Giữ nguyên tệp sửa nhãn.
- [x] Mốc nộp sửa nhãn: tag `fixes-d28` đã được push và xác minh trên remote tại commit `b9a2b6c`, chứa đúng `fixes.csv` đã kiểm. Trạng thái này không xác nhận thời điểm nộp hay coach đã chấm.

## CP06 · Viết báo cáo và chốt quyết định | P4 + từng người · phút 110–135

- [x] P4 điền [báo cáo nhóm một trang](report/team/group_report.md) bằng số tổng hợp. Ghi phát hiện, căn cứ sửa nhãn, khuyến nghị và giới hạn khi quy phần giảm recall cho từng nguyên nhân.
- [x] Tính recall có trọng số theo class bằng cùng bộ trọng số cho v1/v2. Ghi lý do chọn trọng số, tử/mẫu có trọng số và so với recall thường. Báo IDSW riêng.
- [x] Đo lại recall có trọng số trong `.venv`: v1 đạt 7.231/8.658 và v2 đạt 6.762/8.658, khớp báo cáo nhóm.
- [x] Chốt Release, Hold hoặc Rework cùng điều kiện trong `ket-qua/decision.md`. Xuất 5 slide vào `ket-qua/present.pdf`.
- [x] Đủ 5 báo cáo theo [mẫu cá nhân](templates/individual_report.md). Codex soạn thay nhóm theo vai trò và số liệu đã kiểm. Tên trên từng tệp là người được phân công.

## CP07 · Chốt hồ sơ trên GitHub | trưởng nhóm · trước phút 135

- [x] Đối chiếu đủ tệp T1–T6 theo [SUBMISSION.md](SUBMISSION.md), gồm 5 báo cáo cá nhân và PDF 5 slide. Gói `student_pack/`, tệp ZIP và `.venv/` nằm ngoài Git.
- [x] Đã kiểm danh sách stage bằng `git diff --cached --name-only`: chỉ `cp.md`, `ket-qua/metrics_repro.md` và báo cáo cá nhân Nguyễn Hải Đăng; `git diff --cached --check` không báo lỗi. Người dùng đã cho phép push hồ sơ và các tag phù hợp.
- [x] Hồ sơ cuối đã được commit tại `71d2c49`, gắn tag `nop-d28` và push cùng nhánh `main`. Đã xác minh ref trên GitHub trỏ đúng commit này. Các cập nhật trạng thái sau mốc nộp chỉ sửa checklist, không thay bộ kết quả tại tag.
- [x] Đã đối chiếu đủ hồ sơ nhóm, 5 báo cáo cá nhân và PDF 5 slide tại commit của `nop-d28`. Tag `fixes-d28` trỏ `b9a2b6c`; tag `nop-d28` trỏ `71d2c49`. Nhánh `Linh` giữ nguyên tại `3228d1a`.
- [ ] Điều phối xác nhận coach đọc được repo và các tag bằng tài khoản của coach; kiểm ref remote chưa xác nhận quyền truy cập của tài khoản đó.

## CP08 · Trình bày và hoàn tất phần cá nhân | cả nhóm

- [ ] **Phút 135–175** · Trình bày bằng PDF đã nộp và trả lời chất vấn theo lịch lớp.
- [x] Cả 5 báo cáo cá nhân đã có đủ nội dung trả lời 3 câu Exit ticket.
- [ ] **Phút 175–180** · Mỗi người rà lại câu trả lời, gửi Exit ticket qua kênh coach chỉ định và đánh dấu phần gửi ở bảng thành viên. Chưa có xác nhận đã gửi.
- [ ] **Theo hạn LMS** · Mỗi người nộp URL repo nhóm bằng tài khoản LMS của mình và đánh dấu ở bảng thành viên.
