# Tái lập số liệu · Nhóm HaiDang (42)

Trên cùng 6.816 hộp nhãn, v2 khớp ít hơn v1 245 hộp. Recall giảm 3,59 điểm phần trăm và số lần đổi ID tăng 45. Cả bốn chỉ số gộp của mỗi phiên bản khớp thẻ công bố ở độ chính xác hiển thị.

## Lệnh đã chạy

```sh
python -m evalkit --metrics all --v1 --json
python -m evalkit --metrics all --json
```

## Gộp 5 sequence

| Bản | Chỉ số | Công bố | Nhóm đo | Căn cứ |
| --- | --- | ---: | ---: | --- |
| v1 | Recall | 83,4% | 83,4% | 5683/6816 |
| v1 | Precision | 96,8% | 96,8% | 5683/5869 |
| v1 | IDSW | 49 | 49 | Lần đổi ID |
| v1 | Frag | 207 | 207 | Lần track bị phân mảnh |
| v2 | Recall | 79,8% | 79,8% | 5438/6816 |
| v2 | Precision | 95,9% | 95,9% | 5438/5673 |
| v2 | IDSW | 94 | 94 | Lần đổi ID |
| v2 | Frag | 225 | 225 | Lần track bị phân mảnh |

## Theo sequence · v1

| Sequence | Hộp nhãn | Hộp dự đoán | TP | Recall (TP / nhãn) | Precision (TP / dự đoán) | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence · v2

| Sequence | Hộp nhãn | Hộp dự đoán | TP | Recall (TP / nhãn) | Precision (TP / dự đoán) | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đo

Ghép cặp theo BEV IoU ≥ 0,3 trong từng frame, ưu tiên cặp có IoU cao nhất, mỗi hộp dùng tối đa một lần. Khi ghép, evalkit bỏ qua class. Recall và precision gộp dùng tổng TP của 5 sequence chia lần lượt cho tổng số hộp nhãn và tổng số hộp dự đoán.

Trên từng track nhãn, IDSW tăng khi ID dự đoán khác ID ở lần khớp gần nhất, kể cả sau một khoảng mất khớp. Frag đếm số đoạn khớp sau đoạn đầu tiên của mỗi track.

## Kiểm độ nhạy với ngưỡng IoU

Đã chạy lại bằng Python 3.10.11 và NumPy 2.2.6 trong `.venv`. Ở IoU 0,3, số liệu gộp và theo từng sequence khớp các bảng trên. Giữ nguyên dữ liệu, cách khớp và cách gộp, chỉ tăng ngưỡng lên 0,5:

```powershell
.\.venv\Scripts\python.exe -m evalkit --metrics all --v1 --iou 0.5 --json
.\.venv\Scripts\python.exe -m evalkit --metrics all --iou 0.5 --json
```

| Bản | Recall (TP / nhãn) | Precision (TP / dự đoán) | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: |
| v1 | 82,13% (5598/6816) | 95,38% (5598/5869) | 48 | 221 |
| v2 | 78,62% (5359/6816) | 94,47% (5359/5673) | 92 | 233 |

Ở IoU 0,5, v2 khớp ít hơn 239 hộp, recall giảm 3,51 điểm phần trăm, IDSW tăng 44 và Frag tăng 12 so với v1. Ở IoU 0,3, mức giảm recall là 3,59 điểm phần trăm và IDSW tăng 45. Kết luận v2 suy giảm vẫn giữ ở cả hai ngưỡng; đây là kiểm độ nhạy của chỉ số, chưa phải bằng chứng quy nguyên nhân. Chênh lệch tính từ phân số gốc trước khi làm tròn.
