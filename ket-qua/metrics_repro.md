# Tái lập số liệu — Nhóm NhomMNH

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1 --pack data
python -m evalkit --metrics all --pack data
python -m evalkit --metrics all --v1 --consecutive-idsw --pack data
python -m evalkit --metrics all --consecutive-idsw --pack data
python -m evalkit --metrics all --v1 --iou 0.5 --pack data
python -m evalkit --metrics all --iou 0.5 --pack data
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% (0,8338) | 83,4% (83,38%) | 0,0 điểm | 5683 / 6816 | Khớp hoàn toàn với giao thức công bố |
| Recall | v2 | 79,8% (0,7978) | 79,8% (79,78%) | 0,0 điểm | 5438 / 6816 | Khớp hoàn toàn; v2 giảm 3,6 điểm (−245 TP) so với v1 |
| Precision | v1 | 96,8% (0,9683) | 96,8% (96,83%) | 0,0 điểm | 5683 / 5869 | Khớp hoàn toàn với giao thức công bố |
| Precision | v2 | 95,9% (0,9586) | 95,9% (95,86%) | 0,0 điểm | 5438 / 5673 | Khớp hoàn toàn; v2 giảm 1,0 điểm so với v1 |
| IDSW | v1 | 49 | 49 | 0 | 49 lần đổi ID (mọi cặp khớp kế tiếp của cùng track nhãn) | Khớp hoàn toàn (nếu dùng `--consecutive-idsw` chỉ còn 27 lần) |
| IDSW | v2 | 94 | 94 | 0 | 94 lần đổi ID (mọi cặp khớp kế tiếp của cùng track nhãn) | Khớp hoàn toàn; tăng +45 (+91,8%) so với v1 (`--consecutive-idsw` là 51 lần) |
| Frag | v1 | 207 | 207 | 0 | 207 lần đứt đoạn (tổng `(số đoạn khớp liên tiếp − 1)` trên các track nhãn) | Khớp hoàn toàn với giao thức công bố |
| Frag | v2 | 225 | 225 | 0 | 225 lần đứt đoạn (tổng `(số đoạn khớp liên tiếp − 1)` trên các track nhãn) | Khớp hoàn toàn; tăng +18 lần so với v1 |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |
| **GỘP** | **6816** | **5869** | **5683** | **83,4%** | **96,8%** | **49** | **207** |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |
| **GỘP** | **6816** | **5673** | **5438** | **79,8%** | **95,9%** | **94** | **225** |

## Giao thức đã kiểm và kiểm tra độ nhạy

- **Ngưỡng IoU:** BEV IoU ≥ 0,3 (bỏ qua trục `z` và chiều cao `h`).
- **Cách khớp:** Tham lam (greedy) theo IoU giảm dần trong từng frame; hòa thì ưu tiên theo chỉ số dòng nhãn rồi dự đoán.
- **Có xét class không:** Không (`class-agnostic`). Điều này che khuất lỗi nhầm class giữa nhãn và dự đoán (chỉ hiện ra khi tách episode `cls`).
- **Cách gộp sequence:** Cộng toàn bộ tử số và mẫu số của 5 sequence rồi mới chia (micro-average).
- **Kiểm tra độ nhạy ngưỡng IoU (`--iou 0.5`):**
  - v1: Recall = 82,1% (`5598/6816`), Precision = 95,4% (`5598/5869`), IDSW = 48, Frag = 221.
  - v2: Recall = 78,6% (`5359/6816`), Precision = 94,5% (`5359/5673`), IDSW = 92, Frag = 233.
  - **Kết luận độ nhạy:** Khi siết ngưỡng IoU lên 0,5, mức suy giảm Recall từ v1 sang v2 vẫn gần như giữ nguyên (**−3,5 điểm**, giảm 239 TP) và IDSW vẫn tăng gần gấp đôi (**48 → 92**, +44). Như vậy, suy giảm của v2 không phải hiệu ứng giả do chọn ngưỡng IoU = 0,3.
- **Kiểm tra cách đếm IDSW (`--consecutive-idsw`):**
  - Chỉ tính đổi ID giữa hai frame liền kề: v1 = **27**, v2 = **51** (tăng +24, +88,9%).
  - Phần chênh giữa IDSW mặc định và consecutive là **22** (v1) và **43** (v2), cho thấy gần một nửa số lần đổi ID xảy ra sau khi track bị gián đoạn (che khuất hoặc khoảng đứt dữ liệu), và cả hai nhóm đổi ID (liền kề lẫn qua gián đoạn) đều tăng gần gấp đôi ở v2.
- **Điểm bất thường nổi bật theo sequence:**
  - `sequence_03` có Precision thấp hẳn ở **cả v1 (86,4%) lẫn v2 (85,1%)** và Recall thấp nhất (**75,2% / 71,4%**), gợi ý có vấn đề về nhãn/dữ liệu tồn tại sẵn ở cả hai phiên bản.
  - `sequence_02` có IDSW v1 = **0** nhưng v2 nhảy lên **11**, Recall giảm mạnh nhất (**−5,2 điểm**, từ 91,5% xuống 86,3%), và `sequence_01` giảm **−4,9 điểm** (86,1% → 81,2%), cho thấy v2 có hồi quy thật sự.
