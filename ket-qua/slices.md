# Cắt lát và phân tích theo thời gian — Nhóm NhomMNH

Mỗi ô recall ghi tỉ lệ và `(tử số / mẫu số)` theo cùng tập hộp nhãn cho cả v1 và v2 (BEV IoU ≥ 0,3, khớp tham lam). Không có lát nào trong bảng dưới đây có mẫu số dưới 30.

## 1. Bảng cắt lát chính

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch (v2 − v1) | Nhận xét |
| --- | --- | --- | --- | ---: | --- |
| Khoảng cách 0–10 m | `hypot(x, y) < 10 m` | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm | Cả hai bản đều cao, suy giảm nhẹ |
| Khoảng cách 10–25 m | `10 ≤ hypot(x, y) < 25 m` | 87,7% (1594/1818) | 79,8% (1451/1818) | **−7,9 điểm** | **Suy giảm mạnh nhất theo khoảng cách (−143 TP)** |
| Khoảng cách 25–40 m | `25 ≤ hypot(x, y) < 40 m` | 83,7% (1684/2013) | 79,3% (1596/2013) | −4,4 điểm | Suy giảm rõ (−88 TP) |
| Khoảng cách ≥ 40 m | `hypot(x, y) ≥ 40 m` | 78,0% (1913/2452) | 77,7% (1905/2452) | −0,3 điểm | Thấp hơn ở cả hai bản do điểm thưa, gần như không hồi quy |
| Class 1 | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm | Gần như không đổi (−21 TP) |
| Class 2 | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | 0,0 điểm | Không đổi |
| Class 3 | `cls == 3` | 80,6% (125/155) | 80,6% (125/155) | 0,0 điểm | Không đổi |
| Class 4 | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm | Suy giảm nhẹ (−14 TP) |
| **Class 5** | `cls == 5` | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2 điểm** | **Làm thay đổi toàn bộ kết luận: chiếm 210/245 TP bị mất (85,7%)** |
| **< 8 điểm LiDAR trong hộp** | `n_points < 8` (`src=label`) | **8,2% (73/888)** | **8,0% (71/888)** | −0,2 điểm | **Thấp ở cả hai bản** (riêng `0 điểm`: 7,1% (46/649) vs 6,9% (45/649)) |
| 8–20 điểm LiDAR | `8 ≤ n_points ≤ 20` | 93,5% (1072/1146) | 91,3% (1046/1146) | −2,3 điểm | Suy giảm nhẹ |
| 21–50 điểm LiDAR | `21 ≤ n_points ≤ 50` | 91,6% (1317/1438) | 85,0% (1222/1438) | **−6,6 điểm** | Vật có nhiều điểm nhưng v2 bỏ sót mạnh (−95 TP) |
| > 50 điểm LiDAR | `n_points > 50` | 96,3% (3221/3344) | 92,7% (3099/3344) | −3,6 điểm | Vật rất rõ vẫn bị v2 bỏ sót (−122 TP) |
| Gần khoảng đứt dữ liệu (±1 frame) | Trong vòng ±1 frame quanh `gap` hoặc `gap − 1` | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 điểm | Tỉ lệ gộp cao hơn ngoài gap nhưng che khuất biến cố cục bộ ở `sequence_03` |
| Xa khoảng đứt dữ liệu | Ngoài ±1 frame quanh gap | 82,2% (4715/5739) | 78,7% (4515/5739) | −3,5 điểm | Tương đương mức giảm chung |
| **Lát tự chọn: Class 5 & ≥ 20 điểm LiDAR** | `cls == 5` và `n_points ≥ 20` | **95,2% (300/315)** | **35,2% (111/315)** | **−60,0 điểm** | **Bằng chứng trực tiếp lỗi mô hình v2 (MDL)** trên vật rõ, gần, đủ điểm |
| Lát tự chọn: Gần & đủ điểm (`< 25 m`, `≥ 20 pts`) | `hypot(x, y) < 25 m` và `n_points ≥ 20` | 96,8% (2049/2116) | 90,1% (1907/2116) | −6,7 điểm | Mất 142 TP ở vùng đáng lẽ dễ phát hiện nhất |

## 2. Phân tích theo vị trí trong sequence và theo thời gian

| Vị trí trong sequence | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch | Nhận xét |
| --- | --- | --- | ---: | --- |
| Đầu sequence (frame 0–19) | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm | Suy giảm rõ ở v2 |
| Giữa sequence (frame 20–39) | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm | Chứa 2 đợt đột biến lớn ở `sequence_03` và `sequence_04` |
| Cuối sequence (frame 40–59) | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm | Recall giảm dần về cuối ở cả hai bản |

**Các đợt lỗi tập trung đồng loạt trên nhiều track cùng frame:**
1. **`sequence_03`, frame 22–27 (ngay sau khoảng đứt `gap = 21`, timestamp nhảy +2000 ms):**
   - Tại frame 21: `GT = 53`, `TP_v1 = 51`, `TP_v2 = 48`, `FP_v2 = 0`, hộp `0 điểm = 0`.
   - Đột ngột từ frame 22–25: Recall sụp đổ ở **cả v1 lẫn v2** — frame 22 chỉ còn `TP_v1 = 2/35`, `TP_v2 = 2/35` trong khi `FP_v2` vọt lên **34**, số hộp nhãn `0 điểm` vọt lên **21/35**; frame 23 còn `1/24` (cả v1 và v2) với `FP_v2 = 29` và `18/24` hộp nhãn 0 điểm. Tổng cộng có tới **67 episode chồng nhau ở frame 22** và **52 ở frame 23**.
   - Đây là dấu hiệu điển hình của **lỗi quy trình (`PRC`) — lệch đồng bộ frame giữa nhãn và dữ liệu LiDAR/dự đoán** sau khoảng đứt frame 21, giải thích vì sao `sequence_03` có Precision thấp ở cả v1 (86,4%) lẫn v2 (85,1%).
2. **`sequence_04`, frame 18–24 (không nằm gần gap 4 và 7):**
   - Số hộp nhãn có `0 điểm LiDAR` tăng vọt lên **12–28 hộp/frame** (đỉnh điểm frame 23–24: `26/55` và `28/52` hộp nhãn không có điểm LiDAR nào), kéo Recall của **cả v1 và v2** giảm sâu tương đương nhau (frame 24: `v1 = 25/52`, `v2 = 24/52`), trong khi `FP_v2` chỉ từ `0–2`.
   - Ngay tại frame 25, số hộp 0 điểm trở về **0/32** (`TP_v1 = TP_v2 = 31/32`). Điều này cho thấy một đợt **mất điểm cảm biến LiDAR cục bộ (`SNS`)** ở đoạn frame 18–24, không phải lỗi của v2.

## 3. Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Class 5** suy giảm nghiêm trọng nhất: từ **84,5% (441/522)** ở v1 xuống **44,3% (231/522)** ở v2 (**−40,2 điểm phần trăm**, mất 210 TP trên tổng 245 TP suy giảm toàn bộ 5 sequence). Khi lọc riêng **Class 5 có ≥ 20 điểm LiDAR**, Recall rơi tự do **−60,0 điểm** từ **95,2% (300/315)** xuống **35,2% (111/315)**.
- Theo khoảng cách và mật độ điểm, lát **10–25 m** (**−7,9 điểm**, 87,7% → 79,8%) và lát **21–50 điểm LiDAR** (**−6,6 điểm**, 91,6% → 85,0%) giảm mạnh nhất. Lát này **làm thay đổi hoàn toàn kết luận** của đội mô hình: phần lớn suy giảm recall của v2 là hồi quy mô hình (`MDL`) tập trung vào Class 5 ở cự ly gần–trung bình có đủ điểm LiDAR, chứ không phải do nhãn.

## 4. Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **Lát `< 8 điểm LiDAR trong hộp`**: Recall chỉ đạt **8,2% (73/888)** ở v1 và **8,0% (71/888)** ở v2 (chênh −0,2 điểm). Riêng nhóm **`0 điểm LiDAR`** chỉ đạt **7,1% (46/649)** ở v1 và **6,9% (45/649)** ở v2. Đây là giới hạn cảm biến/che khuất (`SNS`, đặc biệt đoạn frame 18–24 ở `sequence_04`) và lệch đồng bộ (`PRC`, frame 22–27 ở `sequence_03`), ảnh hưởng như nhau tới cả v1 và v2.
- **Lát khoảng cách `≥ 40 m`**: thấp ở cả hai bản (**78,0% (1913/2452)** vs **77,7% (1905/2452)**, chênh −0,3 điểm), chủ yếu do điểm LiDAR thưa ở xa (`SNS`).
