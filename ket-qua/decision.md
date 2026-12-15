# Quyết định · HaiDang (42)

| Đối tượng | Quyết định | Căn cứ | Người phụ trách và điều kiện xem xét lại |
| --- | --- | --- | --- |
| Detector và tracker v2 | **Rework** | Class 5 giảm 210 hộp khớp trên 522 hộp nhãn. Recall có trọng số giảm 5,42 điểm phần trăm. IDSW tăng từ 49 lên 94. | Đội detector sửa lỗi bỏ sót class 5, đội tracker rà các lần đổi ID. P1 đo lại trên cùng 5 sequence. Mốc đề xuất để xem xét Release là class 5 đạt ít nhất 441/522, recall có trọng số đạt ít nhất 7.231/8.658 và IDSW không quá 49. |
| Bộ nhãn sequence 04 | **Hold** | Đoạn nhãn nghi dư có 0 điểm LiDAR trong cả 5/5 hộp. Sáu hộp đối chứng gần đó có trung vị 895 điểm. | P3 kiểm che khuất qua các frame liền kề và đối chiếu kết quả chấm của coach cho dòng 1 trong `fixes.csv`. Xem xét chấp nhận bản sửa khi có bằng chứng nhãn dư và kết quả chấm cho thấy chất lượng tăng. |

Các mốc Release ở trên là đề xuất của báo cáo, lấy v1 làm chuẩn so sánh trên bộ đánh giá này. [Phép đo gộp](metrics_repro.md) · [Phân tích lát](slices.md) · [Báo cáo nhóm](../report/team/group_report.md)
