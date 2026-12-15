# Báo cáo cá nhân — Đặng Minh Quân

## 1. Thông tin thành viên

- MSSV: 2A202603171
- Nhóm: HaiDang (42)
- Vai trò Day 28: P2 · Phân loại nguyên nhân · CP04

## 2. Phần việc được phân công

Em phụ trách bàn giao một danh sách phân loại có thể nhập lại vào công cụ của lab. Mẫu dùng mã nhóm 42. Trong bảng phân công, phần của em là mục 09–16, kiểm chéo 17–21. [Mẫu cố định](../../ket-qua/sample40.json)

Theo phân công, em phụ trách phần việc trên. Codex thực hiện phần xử lý, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

### Từ mẫu chung đến bản hợp nhất

Kiểm thứ tự 40 mã theo hàm lấy mẫu của giao diện rồi đối chiếu từng mã với tệp phân loại. Mỗi mục có một mã nguyên nhân, ít nhất một số đo và hướng kiểm tra giả thuyết còn lại. Hàm nhập của giao diện đọc đủ 40/40 mục. Lượt kiểm bổ sung xét hai frame trước và sau lỗi, đồng thời thử tăng ngưỡng IoU từ 0,3 lên 0,5. [Kết quả hợp nhất](../../ket-qua/triage.json)

### Diễn giải kết quả kiểm

Mẫu v2 có 24 mục nghi do mô hình, 13 do nhãn, 3 do cảm biến và 0 do quy trình. Một episode mất khớp khi đổi ngưỡng IoU cho biết kết luận nhạy với cách ghép hộp. Muốn chọn giữa lỗi nhãn và lỗi mô hình còn phải đối chiếu độ ổn định của nhãn và điểm LiDAR quanh vật. Con số 0/40 của nhóm quy trình chỉ mô tả mẫu này. [Giới hạn trong báo cáo nhóm](group_report.md)

## 4. Bài học rút ra

Đơn vị đếm quyết định ý nghĩa của kết quả. Một episode có thể kéo dài nhiều frame, trong khi recall đếm hộp theo frame và mẫu 40 ưu tiên một số loại lỗi. Vì vậy, dùng 24/40 để chia phần suy giảm recall cho mô hình sẽ đánh đồng hai đơn vị đo.
