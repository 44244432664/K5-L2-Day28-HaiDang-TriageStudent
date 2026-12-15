# Recall theo lát · Nhóm HaiDang (42)

**Người phụ trách CP03** — Cao Quang Linh (P1), theo [phân công nhóm](../TEAM.md). Codex đã chạy evalkit trên máy, tổng hợp các lát, đối chiếu với CP02 và soạn báo cáo. Chưa có xác nhận rà soát của P1.

**Class 5 giảm mạnh nhất.** Trên cùng 522 hộp nhãn, số hộp được khớp giảm từ 441 xuống 231. Riêng class này chiếm 210/245 hộp khớp giảm ròng của cả bộ dữ liệu. Class 2 và 3 giữ nguyên recall.

| Lát | Recall v1 (khớp/tổng) | Recall v2 (khớp/tổng) | v2 − v1 (điểm phần trăm) |
| --- | ---: | ---: | ---: |
| Toàn bộ | 83,4% (5683/6816) | 79,8% (5438/6816) | -3,59 |
| Dưới 10 m | 92,3% (492/533) | 91,2% (486/533) | -1,13 |
| Từ 10 đến dưới 30 m | 86,9% (2121/2441) | 79,9% (1950/2441) | -7,01 |
| Từ 30 m trở lên | 79,9% (3070/3842) | 78,1% (3002/3842) | -1,77 |
| Class 1 | 82,8% (3808/4597) | 82,4% (3787/4597) | -0,46 |
| Class 2 | 91,0% (202/222) | 91,0% (202/222) | 0,00 |
| Class 3 | 80,6% (125/155) | 80,6% (125/155) | 0,00 |
| Class 4 | 83,9% (1107/1320) | 82,8% (1093/1320) | -1,06 |
| Class 5 | 84,5% (441/522) | 44,3% (231/522) | -40,23 |
| Dưới 8 điểm | 8,2% (73/888) | 8,0% (71/888) | -0,23 |
| Từ 8 đến 29 điểm | 92,8% (1637/1764) | 89,3% (1576/1764) | -3,46 |
| Từ 30 điểm trở lên | 95,4% (3973/4164) | 91,0% (3791/4164) | -4,37 |
| Đầu · frame 0–19 | 88,0% (2427/2758) | 83,8% (2310/2758) | -4,24 |
| Giữa · frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | -3,96 |
| Cuối · frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | -2,23 |
| Gần khoảng đứt | 89,9% (968/1077) | 85,7% (923/1077) | -4,18 |
| Ngoài vùng gần khoảng đứt | 82,2% (4715/5739) | 78,7% (4515/5739) | -3,48 |

## Điểm LiDAR và khoảng cách

Hộp có dưới 8 điểm LiDAR có recall thấp nhất ở cả hai bản. V2 chỉ khớp ít hơn v1 hai hộp trong lát này. Ít điểm là dấu hiệu cần kiểm tra khi phân loại lỗi, nhưng số tổng hợp chưa đủ để kết luận nguyên nhân cảm biến. Theo khoảng cách, dải 10 đến dưới 30 m mất nhiều hộp khớp nhất (171/245 hộp giảm ròng).

## Lỗi theo thời gian

Đoạn đầu có mức giảm lớn nhất (117 hộp khớp), còn đoạn cuối có recall v2 thấp nhất (1.406/1.884). Gần khoảng đứt, recall giảm 4,18 điểm phần trăm, so với 3,48 điểm ngoài vùng này. Ở v2, có ít nhất hai track nhãn cùng bị bỏ sót trong 28/45 frame gần khoảng đứt (62,2%) và 197/255 frame còn lại (77,3%). Hiện tượng bỏ sót nhiều track cùng lúc xuất hiện ở cả hai vùng, với tỉ lệ frame cao hơn ngoài vùng gần khoảng đứt.

## Cách tính và đối chiếu

Dùng cùng các hộp nhãn cho hai bản. Với từng sequence, chạy `match_all` theo giao thức CP02 rồi đếm số hộp có `lab_match >= 0` trong mỗi lát. Cộng số khớp và số hộp nhãn trên cả 5 sequence trước khi chia. Tính chênh lệch từ phân số gốc trước khi làm tròn.

Khoảng cách là khoảng cách BEV từ tâm hộp nhãn tới xe. Số điểm lấy từ `support.csv` với `src=label`, ghép theo frame và ID nhãn. Với chỗ đứt giữa frame g−1 và g, vùng gần gồm g−2 đến g+1 theo quy ước của evalkit. Frame đầu sequence tự nó không tạo khoảng đứt.

Đã cộng kiểm từng nhóm lát theo khoảng cách, class, số điểm, vị trí và khoảng đứt. Mỗi nhóm đều tái lập tổng CP02 là 5.683/6.816 ở v1 và 5.438/6.816 ở v2. Tất cả các lát trong bảng đều có ít nhất 30 hộp nhãn.
