# Báo cáo cá nhân — Đặng Quốc Thái

## 1. Thông tin thành viên

- MSSV: 2A202603166
- Nhóm: HaiDang (42)
- Vai trò Day 28: P3 · Sửa nhãn · CP05

## 2. Phần việc được phân công

Em phụ trách chuyển các trường hợp nghi lỗi nhãn từ CP04 thành thao tác sửa có căn cứ LiDAR. Phần phân loại được giao là mục 17–24, kiểm chéo 25–29. Câu hỏi khi nhận bàn giao là bằng chứng đã đủ để sửa một nhãn cụ thể hay mới đủ để đánh dấu cần xem lại. [Phân công nhóm](../../cp.md)

Theo phân công, em phụ trách phần việc trên. Codex thực hiện phần xử lý, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

### Vì sao chọn một thao tác sửa?

Trong 40 episode có 13 mục tạm gán LBL. Với đoạn nghi nhãn dư ở sequence 04, cả 5/5 hộp đều có 0 điểm LiDAR dù cách xe dưới 30 m. Sáu hộp đối chứng gần đó trong cùng các frame có trung vị 895 điểm. So sánh này củng cố giả thuyết nhãn dư, đồng thời vẫn để ngỏ khả năng vật bị che khuất cục bộ. [Căn cứ của dòng sửa](group_report.md)

### Kiểm thao tác trước bàn giao

Tệp cuối có một dòng `delete_label`. Bộ đọc CSV và bộ kiểm tra tuần tự ở thẻ 4 chấp nhận 1/1 dòng. Giới hạn của lab là 30 thao tác và chỉ chấm một lần. Với các mục còn lại, dữ liệu hiện có chưa xác định đủ chắc giá trị thay thế để ghi thêm một dòng sửa. [Bảng sửa](../../ket-qua/fixes.csv)

## 4. Bài học rút ra

Kết quả 1/1 xác nhận tệp có thể áp dụng đúng định dạng. Câu hỏi về chất lượng nhãn vẫn cần đối chiếu bằng chứng che khuất và điểm coach trả về. Vì vậy đề xuất dành cho bộ nhãn sequence 04 là Hold. [Điều kiện xem xét lại](../../ket-qua/decision.md)
