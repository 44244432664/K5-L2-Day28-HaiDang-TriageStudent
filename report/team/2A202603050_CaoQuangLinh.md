# Báo cáo cá nhân — Cao Quang Linh

## 1. Thông tin thành viên

- MSSV: 2A202603050
- Nhóm: HaiDang (42)
- Vai trò Day 28: P1 · Đánh giá · CP02–CP03

## 2. Phần việc được phân công

Em phụ trách câu hỏi v2 giảm bao nhiêu trên cùng tập nhãn và mức giảm tập trung ở đâu. Phần bàn giao cho P2 là các lát nên mở lại khi phân loại episode. Trong mẫu 42, phạm vi được giao cho em là mục 01–08, kiểm chéo 09–13.

Theo phân công, em phụ trách phần việc trên. Codex thực hiện phần xử lý, kiểm tra và soạn báo cáo thay nhóm.

## 3. Công việc, bằng chứng và kết quả

### Tái lập phép đo trước khi tìm nguyên nhân

Hai phiên bản được ghép với cùng 6.816 hộp nhãn ở ngưỡng BEV IoU 0,3. Gộp bằng cách cộng số hộp khớp trên 5 sequence rồi mới chia, v1 đạt 5.683/6.816 và v2 đạt 5.438/6.816. Như vậy mất ròng 245 lượt khớp. IDSW được đếm riêng và tăng từ 49 lên 94 lần. [Bảng theo từng sequence](../../ket-qua/metrics_repro.md)

Lượt kiểm độ nhạy giữ nguyên dữ liệu và cách khớp, chỉ tăng IoU lên 0,5: recall v1 đạt 5.598/6.816 (82,13%), v2 đạt 5.359/6.816 (78,62%). Mức giảm là 3,51 điểm phần trăm, so với 3,59 điểm ở IoU 0,3; kết luận v2 suy giảm giữ nguyên ở cả hai ngưỡng. [Kết quả kiểm độ nhạy](../../ket-qua/metrics_repro.md)

### Lát nào thay đổi kết luận?

Ở class 5, mẫu số vẫn là 522 nhưng số khớp giảm từ 441 xuống 231. Riêng lớp này chiếm 210/245 lượt khớp giảm ròng. Với các hộp dưới 8 điểm LiDAR, hai bản chỉ chênh 2 lượt khớp (73/888 và 71/888). Dữ liệu thưa đáng kiểm tra ở từng episode, còn class 5 là điểm cần ưu tiên khi điều tra phần suy giảm của v2. [Kết quả cắt lát](../../ket-qua/slices.md)

## 4. Bài học rút ra

Cách kiểm hữu ích nhất ở chặng này là cộng các lát của cùng một tiêu chí để khôi phục tử số và mẫu số CP02. Khi đánh giá bản sửa của detector, em sẽ giữ nguyên phép ghép và so từng hộp class 5 trên cùng frame. Cách đó phân biệt được hộp mất khớp với hộp mới khớp mà số giảm ròng đã gộp lại.

## 5. Exit ticket

**Câu 1. Phép đo nào giúp phân biệt lỗi nhãn với lỗi mô hình khi cùng xuất hiện một episode miss?**

Em sẽ đo độ lệch giữa tâm hộp nhãn và tâm cụm điểm của vật qua các frame v2 bỏ sót. Nếu độ lệch nhỏ, ổn định và v1 vẫn khớp ở đúng những frame ấy, em nghi lỗi v2. Nếu cụm điểm tiếp tục trên một quỹ đạo còn hộp nhãn lệch dần khỏi đó, em sẽ kiểm lại nhãn.

**Câu 2. Vì sao dùng episode làm đơn vị phân tích? Trong mẫu của nhóm, đếm theo frame cho kết luận nào khác?**

Trong mẫu nhóm 42, đổi ID đứng đầu khi đếm episode (17/40), còn bỏ sót đứng thứ hai (13/40). Cộng theo số frame lỗi trong từng episode thì bỏ sót đứng đầu với 63/138 lượt, còn đổi ID có 17/138. Đếm episode cho biết số đợt sự cố; độ dài của một đợt không làm tăng số lần điều tra nguyên nhân.

**Câu 3. Kết luận nào của nhóm còn chưa chắc chắn và phép đo nào giúp kiểm chứng?**

Class 5 mất ròng 210 hộp khớp, nhưng em chưa chắc bao nhiêu do v2 bỏ sót vật nhìn rõ. Em sẽ ghép từng hộp class 5 giữa hai bản theo sequence, frame và ID nhãn, đếm riêng hai chiều mất khớp và mới khớp, rồi kiểm độ phủ LiDAR ở nhóm mất khớp.
