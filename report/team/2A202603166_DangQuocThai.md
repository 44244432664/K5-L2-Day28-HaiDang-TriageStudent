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

## 5. Exit ticket

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn với lỗi mô hình khi cùng xuất hiện một episode miss?**

Em sẽ so số điểm LiDAR trong hộp nghi dư với các hộp gần đó ở cùng frame. Ở sequence 04, cả 5/5 hộp của đoạn nghi dư có 0 điểm, còn 6 hộp đối chứng có trung vị 895 điểm. Kết quả này khiến em nghi nhãn và cần kiểm che khuất. Nếu vật có cụm điểm rõ nằm ổn định trong hộp mà v2 bỏ sót, em sẽ ưu tiên kiểm detector.

**Câu 2. Vì sao dùng episode làm đơn vị phân tích? Trong mẫu của nhóm, đếm theo frame cho kết luận nào khác?**

Ba episode dương tính giả (FP) tạo ra 13 lượt frame lỗi trong mẫu. Đếm theo frame có thể khiến nhóm tưởng phải điều tra 13 sự cố riêng. Đếm theo episode cho thấy có 3 đoạn cần xem lại, mỗi đoạn giữ được diễn biến của cùng track để quyết định có thiếu nhãn hay không.

**Câu 3. Kết luận nào của nhóm còn chưa chắc chắn và phép đo nào giúp kiểm chứng?**

Em chưa chắc đoạn 5 hộp rỗng điểm là nhãn dư. Em sẽ đo khoảng cách tới cụm điểm chắn trên đường nhìn từ cảm biến tới hộp, rồi kiểm quỹ đạo của vật ở hai đầu đoạn. Nếu có vật chắn và quỹ đạo nối tiếp hợp lý, em sẽ xem lại đề xuất xóa.
