# Báo cáo cá nhân — Cao Quang Linh

**MSSV** 2A202603050 · **Nhóm** HaiDang (42) · **Vai trò** P1, trưởng đánh giá

## 1. Câu hỏi đánh giá và phần việc của em

Đội mô hình công bố recall của v2 thấp hơn v1. Phần việc của em là xác định mức giảm trên cùng tập nhãn, tìm nhóm vật thể chịu ảnh hưởng nhiều nhất và đề xuất phép kiểm trước khi phát hành. Trong mẫu phân loại 40 episode của nhóm, em được giao các mục 01–08 và phạm vi kiểm chéo 09–13. Kết quả đánh giá bên dưới là số tổng hợp trên 5 sequence, mỗi sequence 60 frame. [Phân công nhóm](../../TEAM.md)

## 2. Tái lập kết quả v1 và v2

Trong mỗi frame, phép đo ghép hộp nhãn với hộp dự đoán theo độ chồng lấp khi nhìn từ trên xuống (BEV IoU). Các cặp đạt IoU ≥ 0,3 được xét từ cao xuống thấp, mỗi hộp dùng tối đa một lần. Phép ghép bỏ qua class. Vì vậy, khi tính recall cho class 5, mẫu số gồm toàn bộ hộp **nhãn** class 5. Để tính recall gộp, em dùng tổng số hộp khớp của cả 5 sequence chia cho tổng số hộp nhãn. [Giao thức và kết quả theo sequence](../../ket-qua/metrics_repro.md)

| Chỉ số | v1 | v2 | Thay đổi từ v1 đến v2 |
| --- | ---: | ---: | ---: |
| Recall | 5.683/6.816 (83,38%) | 5.438/6.816 (79,78%) | −3,59 điểm phần trăm |
| Precision | 5.683/5.869 (96,83%) | 5.438/5.673 (95,86%) | −0,97 điểm phần trăm |
| Số lần đổi ID | 49 | 94 | +45 lần |
| Số lần phân mảnh track | 207 | 225 | +18 lần |

Các chênh lệch được tính từ phân số gốc trước khi làm tròn. Khi tăng ngưỡng IoU lên 0,5, v1 còn khớp 5.598/6.816 hộp và v2 khớp 5.359/6.816 hộp. Recall vẫn giảm 3,51 điểm phần trăm. Số lần đổi ID cũng tăng từ 48 lên 92. Như vậy, kết luận về chiều suy giảm của cả detector và tracker giữ nguyên ở hai ngưỡng đã thử.

## 3. Mức giảm tập trung ở đâu?

| Lát dữ liệu | Số hộp khớp / số hộp nhãn ở v1 | Số hộp khớp / số hộp nhãn ở v2 | Số lượt khớp giảm ròng |
| --- | ---: | ---: | ---: |
| Class 5 | 441/522 | 231/522 | 210 |
| Cách xe từ 10 đến dưới 30 m | 2.121/2.441 | 1.950/2.441 | 171 |
| Hộp có dưới 8 điểm LiDAR | 73/888 | 71/888 | 2 |
| 20 frame đầu mỗi sequence | 2.427/2.758 | 2.310/2.758 | 117 |

**Class 5 là ưu tiên điều tra.** Recall của lớp này giảm từ 84,48% xuống 44,25%, trong khi class 2 và class 3 giữ nguyên số hộp khớp. Dải 10–30 m cũng giảm mạnh. Một hộp class 5 có thể đồng thời nằm trong dải khoảng cách đó, nên cộng 210 với 171 sẽ đếm trùng. Phép cộng kiểm chỉ thực hiện giữa các lát loại trừ nhau của cùng một tiêu chí. [Bảng phân tích đầy đủ](../../ket-qua/slices.md)

**Dữ liệu thưa và lỗi theo thời gian cần được đọc riêng.** Với hộp dưới 8 điểm LiDAR, recall đã thấp từ v1 và chỉ giảm thêm hai lượt khớp. Ở v2, ít nhất hai track cùng bị bỏ sót trong 28/45 frame gần khoảng đứt và 197/255 frame ngoài vùng này. Chỉ riêng việc một lỗi xuất hiện gần khoảng đứt chưa đủ để gán nguyên nhân quy trình.

## 4. Đối chiếu từng hộp và đề xuất cho đội mô hình

Hai tổng số có thể che mất trường hợp hộp này mất khớp nhưng hộp khác mới khớp. Phép đối chiếu cùng hộp nhãn theo sequence, frame và ID cho thấy ở ngưỡng 0,3 có **245 hộp chỉ v1 khớp và 0 hộp chỉ v2 khớp**. Riêng class 5 có 231 hộp được cả hai bản khớp, 210 hộp chỉ v1 khớp và 81 hộp cả hai bản đều bỏ sót. Ba nhóm cộng lại đúng 522 hộp nhãn.

Trong 210 hộp class 5 mất khớp, **208 hộp có ít nhất 8 điểm LiDAR**, trong đó 156 hộp có ít nhất 30 điểm. Số đếm này giúp chọn trường hợp để xem lại. Để kết luận vật có nhìn rõ hay nhãn có đặt đúng tâm, còn phải xét phân bố điểm và mức che khuất. Tương tự, 24/40 episode tạm gán lỗi mô hình chỉ mô tả mẫu đã chọn. Mỗi episode có thể kéo dài nhiều frame, nên tỉ lệ này chưa cho biết mô hình gây ra bao nhiêu trong 245 lượt khớp bị mất. [Báo cáo nhóm](group_report.md)

Em đề xuất giữ quyết định **Rework** cho v2. Đội detector nên rà trước các hộp class 5 mà v1 còn khớp, còn đội tracker cần điều tra 45 lần đổi ID tăng thêm. Khi đánh giá bản sửa trên cùng bộ dữ liệu, các mốc tham chiếu của nhóm là class 5 đạt ít nhất 441/522, recall có trọng số đạt ít nhất 7.231/8.658 và số lần đổi ID tối đa 49. [Điều kiện xem xét lại](../../ket-qua/decision.md)

## 5. Điều em rút ra và exit ticket

Bài học quan trọng nhất với em là chọn đúng đơn vị phân tích. Tổng số hộp cho biết quy mô suy giảm. Ghép cùng hộp giữa hai bản cho biết những trường hợp nào thay đổi. Gom theo episode giúp giữ đủ diễn biến để điều tra nguyên nhân của một sự cố.

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn và lỗi mô hình khi cùng xuất hiện một episode bỏ sót?**

Em sẽ đo khoảng cách từ tâm nhãn đến tâm cụm điểm của vật ở các frame bỏ sót và hai frame kế cận. Nếu cụm điểm di chuyển liên tục, nhãn vẫn bám sát cụm và v1 còn khớp, em nghi v2 bỏ sót. Nếu cụm điểm đi theo một quỹ đạo còn tâm nhãn đột ngột lệch ra ngoài, em ưu tiên rà nhãn. Khi quá ít điểm để xác định tâm cụm, em giữ cả hai giả thuyết và xem tiếp các frame vật hiện rõ hơn.

**Câu 2. Vì sao phân tích theo episode? Khi nào đếm theo frame cho kết luận khác?**

Trong mẫu của nhóm, đổi ID xuất hiện nhiều đợt nhất (17/40 episode), kế đến là bỏ sót (13/40). Khi cộng số frame lỗi bên trong từng episode, bỏ sót đứng đầu với 63/138 lượt, còn đổi ID có 17/138 lượt. Con số 138 là tổng lượt frame của các episode, một frame có thể xuất hiện ở nhiều track. Em dùng episode khi phân công điều tra và dùng lượt frame khi muốn biết kiểu lỗi nào kéo dài hơn. [Mẫu nhóm 42](../../ket-qua/sample40.json)

**Câu 3. Kết luận nào còn chưa chắc chắn và em sẽ kiểm chứng thế nào?**

Em chưa chắc mức giảm 40,23 điểm phần trăm của class 5 sẽ lặp lại trên hành trình khác. Em sẽ chạy v1 và v2 trên cùng một tập sequence độc lập, giữ nguyên ngưỡng BEV IoU 0,3, ghi tử số và mẫu số recall của class 5 rồi tách hai chiều mất khớp và mới khớp. Nếu suy giảm tiếp tục tập trung vào các hộp có nhiều điểm, bước tiếp theo là so đầu ra detector trước và sau lọc theo điểm tin cậy để xác định ở bước nào hộp dự đoán biến mất.
