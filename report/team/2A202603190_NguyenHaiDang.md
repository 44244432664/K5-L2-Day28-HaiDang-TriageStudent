# Báo cáo cá nhân — Nguyễn Hải Đăng

## 1. Thông tin thành viên

- MSSV: 2A202603190
- Nhóm: HaiDang (42)
- Vai trò Day 28: P5 · Điều phối và bàn giao · CP01–CP07

## 2. Phần việc được phân công

Em phụ trách giữ mã nhóm 42 nhất quán giữa công cụ, tệp mẫu và hồ sơ nộp, đồng thời theo dõi hai mốc có tag. Ở CP04, phần được giao là mục 33–40, kiểm chéo 01–05. Trạng thái từng mốc và người phụ trách được ghi trong [checklist nhóm](../../cp.md).

Theo phân công, em phụ trách phần việc trên. Codex thực hiện phần xử lý, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

### Kiểm đầu vào và sản phẩm giữa các chặng

Ở CP01, thư mục Data-VF có 5 sequence nhưng thiếu các bảng nhãn và dự đoán của lab. Sau khi giải nén đúng gói, `python check_setup.py` trả về “Sẵn sàng.” Ở CP04, hai phép kiểm bàn giao là đủ 40 mã riêng biệt theo đúng thứ tự mẫu 42 và giao diện nhập được 40/40 mục có bằng chứng bằng số. [Mẫu](../../ket-qua/sample40.json) · [Bản phân loại](../../ket-qua/triage.json)

### Theo dõi mốc chấm một lần

CP05 có một thao tác sửa đã qua kiểm tra định dạng. Tag `fixes-d28` đã được push và xác minh trên GitHub tại commit `b9a2b6c`, chứa đúng tệp sửa đã kiểm. Hồ sơ CP06 gồm báo cáo nhóm, quyết định, PDF 5 slide và 5 báo cáo cá nhân. Ở CP07, tag `nop-d28` đã được push và xác minh tại commit `71d2c49`, cùng bộ hồ sơ trên nhánh `main`; checklist sau khi xác minh được cập nhật tại commit `3ccc0b5`. Quyền đọc của coach và kết quả chấm vẫn cần được xác nhận theo hướng dẫn của lớp. [Bảng sửa](../../ket-qua/fixes.csv) · [Quy định nộp](../../SUBMISSION.md)

## 4. Bài học rút ra

Một tệp có mặt trên máy, một tệp qua kiểm tra và một tệp coach đọc được là ba trạng thái có bằng chứng khác nhau. Việc ghi riêng các trạng thái giúp người nhận bàn giao biết chính xác còn phải kiểm gì, nhất là khi tag sửa nhãn chỉ được chấm một lần.

## 5. Exit ticket

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn với lỗi mô hình khi cùng xuất hiện một episode miss?**

Trước khi chuyển một lỗi miss cho đội nhãn, em sẽ đo tỉ lệ điểm của cụm vật thể nằm trong hộp nhãn ở các frame kế cận và trong đoạn lỗi. Nếu tỉ lệ duy trì cao khi v2 bỏ sót, em chuyển cho đội mô hình. Nếu cụm điểm của vật nằm nhất quán ngoài hộp, em chuyển cho đội nhãn kiểm vị trí.

**Câu 2. Vì sao dùng episode làm đơn vị phân tích? Trong mẫu của nhóm, đếm theo frame cho kết luận nào khác?**

Trong mẫu, 17 episode đổi ID tương ứng 17 lượt frame lỗi, còn 5 episode sai kích thước tương ứng 36 lượt. Chia việc theo số lượt frame sẽ đặt sai kích thước lên trước dù đổi ID có nhiều sự cố riêng cần xem hơn. Chia theo episode cũng giữ trọn diễn biến của một sự cố cho người phụ trách.

**Câu 3. Kết luận nào của nhóm còn chưa chắc chắn và phép đo nào giúp kiểm chứng?**

Em chưa chắc kết luận ưu tiên sửa class 5 sẽ giữ nguyên ngoài 5 sequence của buổi lab. Em sẽ đo lại recall class 5 và IDSW trên một tập sequence độc lập bằng cùng giao thức CP02, ghi cả tử số và mẫu số để kiểm tra mức suy giảm có lặp lại trước khi chốt Release.
