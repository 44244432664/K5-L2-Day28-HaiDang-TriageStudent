# Báo cáo cá nhân — Nguyễn Hải Đăng

## 1. Thông tin thành viên

- MSSV: 2A202603190
- Nhóm: HaiDang (42)
- Vai trò Day 28: P5 · Điều phối và bàn giao · CP01–CP06

## 2. Phần việc được phân công

Em phụ trách giữ mã nhóm 42 nhất quán giữa công cụ, tệp mẫu và hồ sơ nộp, đồng thời theo dõi hai mốc có tag. Ở CP04, phần được giao là mục 33–40, kiểm chéo 01–05. Trạng thái từng mốc và người phụ trách được ghi trong [checklist nhóm](../../cp.md).

Theo phân công, em phụ trách phần việc trên. Codex thực hiện phần xử lý, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

### Kiểm đầu vào và sản phẩm giữa các chặng

Ở CP01, thư mục Data-VF có 5 sequence nhưng thiếu các bảng nhãn và dự đoán của lab. Sau khi giải nén đúng gói, `python check_setup.py` trả về “Sẵn sàng.” Ở CP04, hai phép kiểm bàn giao là đủ 40 mã riêng biệt theo đúng thứ tự mẫu 42 và giao diện nhập được 40/40 mục có bằng chứng bằng số. [Mẫu](../../ket-qua/sample40.json) · [Bản phân loại](../../ket-qua/triage.json)

### Theo dõi mốc chấm một lần

CP05 có một thao tác sửa đã qua kiểm tra định dạng. Tag `fixes-d28` đánh dấu bản cục bộ đã chuẩn bị cho mốc phút 110. Hồ sơ CP06 gồm báo cáo nhóm, quyết định, PDF 5 slide và 5 báo cáo cá nhân. Khi xác nhận nộp, cần kiểm tag trên repo đích và quyền đọc của coach theo hướng dẫn của lớp. [Bảng sửa](../../ket-qua/fixes.csv) · [Quy định nộp](../../SUBMISSION.md)

## 4. Bài học rút ra

Một tệp có mặt trên máy, một tệp qua kiểm tra và một tệp coach đọc được là ba trạng thái có bằng chứng khác nhau. Việc ghi riêng các trạng thái giúp người nhận bàn giao biết chính xác còn phải kiểm gì, nhất là khi tag sửa nhãn chỉ được chấm một lần.
