# Báo cáo cá nhân — Đặng Quốc Thái

## 1. Thông tin thành viên

- MSSV: 2A202603166
- Nhóm: HaiDang (42)
- Vai trò Day 28: P3 · Sửa nhãn · CP05

## 2. Phần việc được phân công

Em phụ tráEm phụ trách CP05: kiểm các đoạn nhãn nghi sai và đề xuất thao tác sửa có bằng chứng LiDAR.

Theo phân công, Codex thực hiện phần xử lý dữ liệu, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

Từ 40 episode, 13 mục được tạm gán LBL.

Đoạn nghi nhãn dư sequence 04, track 1347 có 5/5 hộp chứa 0 điểm LiDAR trong frame 28–32, dù cách xe dưới 30 m. Sáu hộp đối chứng gần đó có trung vị 895 điểm.

Tệp [fixes.csv](../../ket-qua/fixes.csv) chứa 1 dòng `delete_label`. Bộ đọc CSV và kiểm tuần tự chấp nhận 1/1 dòng. Thao tác này vẫn cần xác nhận che khuất và kết quả chấm của coach.

## 4. Bài học rút ra

Không đủ bằng chứng chỉ dựa trên số điểm bằng 0 để khẳng định nhãn dư. Cần kiểm cụm điểm che khuất và quỹ đạo vật ở các frame liền kề trước khi sửa.

## 5. Exit ticket

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn với lỗi mô hình khi cùng xuất hiện một episode miss?**

Em sẽ so số điểm LiDAR trong hộp nghi dư với các hộp gần đó ở cùng frame. Ở sequence 04, cả 5/5 hộp của đoạn nghi dư có 0 điểm, còn 6 hộp đối chứng có trung vị 895 điểm. Kết quả này khiến em nghi nhãn và cần kiểm che khuất. Nếu vật có cụm điểm rõ nằm ổn định trong hộp mà v2 bỏ sót, em sẽ ưu tiên kiểm detector.

**Câu 2. Vì sao dùng episode làm đơn vị phân tích? Trong mẫu của nhóm, đếm theo frame cho kết luận nào khác?**

Episode giữ trọn diễn biến của một track. Ba episode FP của mẫu tạo 13 lượt frame lỗi; đếm frame có thể hiểu thành 13 sự cố riêng, trong khi thực tế chỉ có 3 đoạn cần xem lại.

**Câu 3. Kết luận nào của nhóm còn chưa chắc chắn và phép đo nào giúp kiểm chứng?**

Chưa chắc 5 hộp rỗng điểm ở track 1347 là nhãn dư. Cần đo cụm điểm chắn trên đường nhìn từ cảm biến và kiểm quỹ đạo vật ở hai đầu đoạn trước khi chấp nhận xóa nhãn.
