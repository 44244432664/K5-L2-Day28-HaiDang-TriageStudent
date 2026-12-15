# Báo cáo gửi đội mô hình · HaiDang (42)

**Đề xuất Rework cho v2.** Trên 5 sequence, v2 khớp ít hơn 245 hộp và tăng 45 lần đổi ID so với v1. Class 5 chiếm 210 trong 245 hộp giảm ròng.

| Phép đo | v1 | v2 | Thay đổi |
| --- | ---: | ---: | ---: |
| Recall | 5.683/6.816 (83,38%) | 5.438/6.816 (79,78%) | −3,59 điểm % |
| Recall có trọng số | 7.231/8.658 (83,52%) | 6.762/8.658 (78,10%) | −5,42 điểm % |
| Đổi ID (IDSW) | 49 | 94 | +45 lần |

Ghép theo BEV IoU ≥ 0,3. Cả hai bản dùng trọng số 2 cho class 4–5 và 1 cho class 1–3 để đánh giá độ nhạy khi ưu tiên hai lớp này. Tử số là tổng trọng số hộp nhãn khớp, mẫu số là tổng trọng số mọi hộp nhãn. Mức giảm lớn hơn recall thường 1,82 điểm phần trăm, tính từ phân số gốc. Khi tăng IoU lên 0,5, recall v2 vẫn thấp hơn v1 3,51 điểm phần trăm; kết luận suy giảm giữ nguyên ở cả hai ngưỡng ([kết quả kiểm độ nhạy](../../ket-qua/metrics_repro.md)).

## Phát hiện và ưu tiên

1. **Mô hình · ưu tiên cao.** Recall class 5 giảm từ 441/522 xuống 231/522, trong khi class 2 và 3 giữ nguyên. Đội detector cần so các hộp cùng frame để tìm trường hợp v1 khớp nhưng v2 bỏ sót. Đội tracker cần kiểm các lần đổi ID tăng thêm.
2. **Nhãn · cần xác minh.** Dòng 1 của `fixes.csv` đề xuất xóa đoạn nhãn nghi dư ở sequence 04. Cả 5/5 hộp có 0 điểm LiDAR dù cách xe dưới 30 m. Sáu hộp đối chứng gần đó đạt trung vị 895 điểm. Đội nhãn cần kiểm khả năng che khuất cục bộ. Mức cải thiện chờ coach chấm.
3. **Cảm biến · kiểm tra tiếp.** Với hộp có dưới 8 điểm LiDAR, recall thấp ở cả v1 (73/888) và v2 (71/888). Kiểm mật độ điểm quanh vật trước khi quy lỗi cho detector.

**Giới hạn quy nguyên nhân.** Mẫu 40 episode v2 có 24/40 mục tạm gán MDL, 13/40 LBL, 3/40 SNS và 0/40 PRC. Mẫu ưu tiên một số loại lỗi, mỗi episode có thể kéo dài nhiều frame. Chưa đủ chứng cứ để chia mức giảm 3,59 điểm phần trăm theo bốn nguyên nhân. Điều kiện đánh giá lại được ghi trong [quyết định](../../ket-qua/decision.md).
