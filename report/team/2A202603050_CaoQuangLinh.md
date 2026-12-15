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

### Lát nào thay đổi kết luận?

Ở class 5, mẫu số vẫn là 522 nhưng số khớp giảm từ 441 xuống 231. Riêng lớp này chiếm 210/245 lượt khớp giảm ròng. Với các hộp dưới 8 điểm LiDAR, hai bản chỉ chênh 2 lượt khớp (73/888 và 71/888). Dữ liệu thưa đáng kiểm tra ở từng episode, còn class 5 là điểm cần ưu tiên khi điều tra phần suy giảm của v2. [Kết quả cắt lát](../../ket-qua/slices.md)

## 4. Bài học rút ra

Cách kiểm hữu ích nhất ở chặng này là cộng các lát của cùng một tiêu chí để khôi phục tử số và mẫu số CP02. Khi đánh giá bản sửa của detector, em sẽ giữ nguyên phép ghép và so từng hộp class 5 trên cùng frame. Cách đó phân biệt được hộp mất khớp với hộp mới khớp mà số giảm ròng đã gộp lại.
