# Báo cáo cá nhân - Nguyễn Tuấn Hưng

## 1. Thông tin thành viên

- MSSV: 2A202603199
- Nhóm: HaiDang (42)
- Vai trò Day 28: P4 - báo cáo, QC và quyết định
- Phân công CP04: phân loại episode 25-32; kiểm chéo episode 33-37
- Phân công CP06: tổng hợp phát hiện, quyết định cho từng đối tượng và biên tập báo cáo một trang

## 2. Phần việc đã thực hiện

### 2.1. Phân loại và kiểm chứng episode

Theo thứ tự mẫu chung của mã 42, em phụ trách dải episode 25-32. Trước khi ghi mã nguyên nhân, em đối chiếu loại lỗi, frame lỗi, nhãn/dự đoán liên quan và dữ liệu LiDAR trong cửa sổ hai frame trước/sau. Lượt phản biện của P4 cũng kiểm lại 5 episode 33-37 để tránh một loại lỗi được gán MDL hàng loạt khi chưa có bằng chứng.

Trong CP04, bản tổng hợp ghi nhận 40/40 episode duy nhất, đúng thứ tự và 40/40 bằng chứng có số; giao diện nhập nhận đủ 40 mục mà không thay mã hay bằng chứng. Đây là kiểm tính đúng mẫu, thứ tự và định dạng, chưa phải xác nhận độ đúng nguyên nhân bởi coach.

### 2.2. Kiểm QC số liệu và báo cáo

Ở CP06, em kiểm các nhận định bắt buộc phải có tử số, mẫu số hoặc số lần, gồm:

- Recall tổng và recall theo từng class trên cùng tập 6.816 hộp nhãn.
- Recall class 5: v1 khớp 441/522, v2 khớp 231/522.
- IDSW riêng: v1 là 49 lần và v2 là 94 lần.
- Số lần bỏ sót ròng: v2 khớp ít hơn v1 245 hộp.
- Dữ liệu sửa nhãn: 5/5 hộp ở sequence 04 đều có 0 điểm LiDAR.

Em đối chiếu các con số này với [số liệu tái lập](../../ket-qua/metrics_repro.md), [bản cắt lát](../../ket-qua/slices.md) và [bảng sửa nhãn](../../ket-qua/fixes.csv). Mọi chênh lệch làm tròn được tính từ phân số gốc thay vì cộng số phần trăm đã làm tròn.

### 2.3. Tổng hợp recall có trọng số

Em dùng cùng bộ trọng số cho hai phiên bản:

- Class 1-3: trọng số 1.
- Class 4-5: trọng số 2.

Mẫu số có trọng số là 8.658, gồm 4.597 + 222 + 155 + 2 x 1.320 + 2 x 522. Cách tính từng phiên bản:

| Bản | Tử số có trọng số | Mẫu số có trọng số | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | 3.808 + 202 + 125 + 2 x 1.107 + 2 x 441 = 7.231 | 8.658 | 83,52% |
| v2 | 3.787 + 202 + 125 + 2 x 1.093 + 2 x 231 = 6.762 | 8.658 | 78,10% |

Do đó, recall có trọng số giảm 5,42 điểm phần trăm. Mức giảm này lớn hơn recall thường 3,59 điểm phần trăm vì class 4-5 được ưu tiên gấp đôi.

IDSW không được gộp vào recall có trọng số. Chỉ số này được báo riêng để người nhận không hiểu phép giảm recall có trọng số cũng bao gồm số lần đổi ID. V1 có 49 IDSW, v2 có 94 IDSW, tăng 45 lần.

### 2.4. Chuyển phát hiện thành khuyến nghị

Dựa trên hai phiên bản dùng cùng tập 6.816 hộp nhãn, em soạn phần phát hiện trong [báo cáo nhóm](group_report.md) và điều kiện xem xét lại trong [quyết định](../../ket-qua/decision.md):

- Với detector/tracker v2: đề xuất **Rework**. Dữ liệu cho thấy class 5 giảm từ 441/522 xuống 231/522, chiếm 210/245 hộp khớp ròng bị mất; đồng thời recall có trọng số giảm 5,42 điểm phần trăm và IDSW tăng 45 lần.
- Với bộ nhãn sequence 04: đề xuất **Hold** cho thao tác sửa. Cả 5 hộp trong đoạn nhãn bị nghi dư có 0 điểm LiDAR, trong khi 6 hộp đối chứng gần đó có trung vị 895 điểm. Vị trí che khuất và ảnh hưởng thực tế cần P3 đối chiếu với frame liền kề và kết quả chấm của coach.
- Với hiện tượng ít điểm: chưa quy lỗi cho detector. Lát dưới 8 điểm LiDAR có recall thấp ở cả v1 và v2, nhưng chỉ hai hộp khớp ròng bị mất trong lát này. Cần đo mật độ và phủ cụm điểm trước khi kết luận.

Quyết định Rework có ba mốc đề xuất để xem xét lại: class 5 đạt ít nhất 441/522, recall có trọng số đạt ít nhất 7.231/8.658 và IDSW không quá 49. Bộ sequence 04 chỉ chuyển từ Hold sang chấp nhận khi có bằng chứng che khuất hoặc coach xác nhận thao tác sửa làm tăng chất lượng nhãn.

## 3. Kiểm chứng và điều đã học

Mức suy giảm tổng thể có thể kiểm bằng phép đếm hộp: v2 mất 245 hộp khớp trên tổng 6.816 hộp nhãn. Nhưng không thể trực tiếp quy 245 hộp này cho bốn nguyên nhân dựa trên một mẫu 40 episode. Trong mẫu tạm phân loại, 24/40 episode được gán MDL, 13/40 LBL, 3/40 SNS và 0/40 PRC; nhiều episode kéo dài nhiều frame. Một episode có thể phục vụ nhiều giả thuyết và mã MDL, LBL hay SNS chỉ là giả thuyết tạm nếu chưa có hình ảnh, quỹ đạo hoặc LiDAR đủ để phân biệt.

Điều em rút ra là một báo cáo đúng cần tách ba tầng: số đo tổng hợp, bằng chứng theo lát/episode và quyết định có điều kiện. Các con số về recall giúp xác định nơi suy giảm; kiểm lớp, khoảng cách, frame và IoU giúp tìm lát nhạy; phân loại episode giúp tạo giả thuyết. Chỉ kết quả trong cửa sổ evidence mới đủ để chốt nguyên nhân và mức sửa ưu tiên.

Codex thực hiện phần xử lý dữ liệu, kiểm định định dạng và soạn thảo thay nhóm. Nội dung cuối vẫn được đối chiếu với các tệp kết quả và rubric hiện có; tính chính xác của mã nguyên nhân vẫn cần coach xác nhận.

## 4. Exit ticket

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn với lỗi mô hình khi cùng xuất hiện một episode miss?**

Em sẽ so hộp nhãn với cụm điểm LiDAR trong episode và ở hai frame liền kề:

- Nếu cụm điểm ổn định, nằm trong hộp nhãn và v1 cũng bắt vật nhưng v2 bỏ sót, giả thuyết chính là detector, không phải nhãn.
- Nếu hộp nhãn lệch đáng kể khỏi cụm điểm hoặc phần lớn cụm nằm ngoài hộp trong suốt cửa sổ lỗi, em ghi giả thuyết nhãn sai vị trí hoặc sai kích thước.
- Nếu cụm điểm tự nó thưa hoặc bị che khuất, em gán tạm SNS/LBL và ghi phép đo bổ sung chứ không quy ngay cho mô hình.

**Câu 2. Vì sao dùng episode làm đơn vị phân tích? Trong mẫu của nhóm, đếm theo frame cho kết luận nào khác?**

Episode giữ nguyên chuỗi diễn biến của một sự cố, phù hợp để kiểm lý do lỗi có lặp lại hay chỉ xảy ra một frame. Mẫu 40 episode có 17 episode đổi ID, 13 episode bỏ sót và 5 episode sai kích thước.

Nếu đếm theo frame, bỏ sót ảnh hưởng 63/138 frame còn đổi ID chỉ 17/138 frame. Như vậy đếm theo frame cho biết sai kích thước kéo dài ở 36 frame có thể là lỗi ảnh hưởng thời gian, nhưng không thể thay thế đếm episode khi cần biết một sự cố có bao nhiêu lần xuất hiện riêng. Báo cáo nên giữ cả hai đơn vị.

**Câu 3. Kết luận nào của nhóm còn chưa chắc chắn và phép đo nào giúp kiểm chứng?**

Mức giảm recall có trọng số 5,42 điểm phần trăm chỉ được đo trên 5 sequence hiện có và mức ưu tiên class 4-5 có thể chưa đúng với mục tiêu triển khai. Em sẽ tính lại với bộ trọng số do đội sử dụng trên tập sequence độc lập, giữ nguyên v1 làm chuẩn và ghi cả recall thường, recall có trọng số, IDSW và recall class 5.

Quyết định sửa class 5 chỉ được xác nhận nếu kết quả độc lập lặp lại mẫu giảm class 5 và đồng thời mã MDL được kiểm lại bằng dữ liệu frame. Nếu mức suy giảm không lặp lại ngoài bộ hiện tại, kết luận chuyển thành kiểm thử thêm thay vì Release/Rework chắc chắn.
