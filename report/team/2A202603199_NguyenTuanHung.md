# Báo cáo cá nhân — Nguyễn Tuấn Hưng

## 1. Thông tin thành viên

- MSSV: 2A202603199
- Nhóm: HaiDang (42)
- Vai trò Day 28: P4 · Tổng hợp báo cáo và quyết định · CP06

## 2. Phần việc được phân công

Em phụ trách chuyển kết quả của P1–P3 thành báo cáo một trang, quyết định cho từng đối tượng và bài trình bày 5 slide. Phần CP04 được giao là mục 25–32, kiểm chéo 33–37. Khi tổng hợp, hai phép đếm cần được ghi đúng đơn vị là hộp khớp theo frame và episode lỗi. [Báo cáo gửi đội mô hình](group_report.md)

Theo phân công, em phụ trách phần việc trên. Codex thực hiện phần xử lý, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

### Kiểm lại phép tính có trọng số

Báo cáo chọn trọng số 2 cho class 4–5 và 1 cho ba class còn lại để xem kết luận thay đổi thế nào khi ưu tiên hai lớp này. Trên cùng mẫu số 8.658, v1 có 7.231 đơn vị trọng số khớp (83,52%), v2 có 6.762 (78,10%). Mức giảm từ phân số gốc là 5,42 điểm phần trăm, lớn hơn mức giảm recall thường 3,59 điểm phần trăm. IDSW tăng từ 49 lên 94 lần và được báo riêng. [Số liệu tái lập](../../ket-qua/metrics_repro.md)

### Chuyển phát hiện thành điều kiện đánh giá lại

Đề xuất Rework cho detector và tracker v2 vì class 5 mất ròng 210 lượt khớp, đồng thời số lần đổi ID tăng 45. Ba mốc đề xuất khi đo lại là class 5 đạt ít nhất 441/522, recall có trọng số đạt ít nhất 7.231/8.658 và IDSW tối đa 49. Bộ nhãn sequence 04 có quyết định Hold riêng để đội nhãn kiểm khả năng che khuất. [Quyết định](../../ket-qua/decision.md) · [Năm slide trình bày](../../ket-qua/present.pdf)

## 4. Bài học rút ra

Điều dễ diễn giải quá mức là gán 24/40 episode nghi do mô hình thành 60% phần recall bị mất. Bằng chứng đủ mạnh để ưu tiên sửa class 5 là so sánh 441/522 với 231/522 trên cùng tập nhãn. Việc chia mức giảm cho bốn nguyên nhân cần thêm phép so theo từng hộp và frame.

## 5. Exit ticket

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn với lỗi mô hình khi cùng xuất hiện một episode miss?**

Em sẽ đo độ lệch giữa tâm nhãn và cụm điểm LiDAR ở các frame ngay trước và trong episode miss. Nếu nhãn bám sát cụm điểm khi v2 mất khớp, em nghi detector. Nếu độ lệch tăng đột ngột trong khi cụm điểm vẫn di chuyển đều, em sẽ ghi giả thuyết nhãn sai vị trí.

**Câu 2. Vì sao dùng episode làm đơn vị phân tích? Trong mẫu của nhóm, đếm theo frame cho kết luận nào khác?**

Đổi ID phổ biến nhất nếu báo cáo theo episode, với 17/40 so với 13/40 đợt bỏ sót. Bỏ sót lại ảnh hưởng nhiều lượt frame hơn, với 63/138 so với 17/138 lượt đổi ID. Đếm theo episode phù hợp khi báo số sự cố cần phân tích nguyên nhân. Số lượt frame bổ sung thông tin về thời gian lỗi kéo dài.

**Câu 3. Kết luận nào của nhóm còn chưa chắc chắn và phép đo nào giúp kiểm chứng?**

Em chưa chắc mức giảm recall có trọng số 5,42 điểm phần trăm đại diện cho mức ảnh hưởng khi triển khai. Em sẽ tính lại trên cùng các cặp hộp với những bộ trọng số do đội sử dụng đề xuất, rồi so mức giảm và thứ tự ưu tiên sửa. Cách này cho biết kết luận nhạy thế nào với việc ưu tiên class 4–5.
