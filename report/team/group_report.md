# Báo cáo gửi đội mô hình — Nhóm NhomMNH

*Báo cáo một trang (chỉ dùng số liệu tổng hợp; không chứa ảnh, nhãn thô hay số liệu từng hộp riêng lẻ của dữ liệu VinFast).*

## Kết luận ngắn

Nhóm tái lập khớp 100% số liệu công bố (recall gộp giảm 3,6 điểm từ 83,4% xuống 79,8%; IDSW tăng từ 49 lên 94), nhưng **bác bỏ kết luận rằng nguyên nhân chính nằm ở nhãn dữ liệu**. Phần lớn suy giảm của v2 là hồi quy mô hình (**MDL**) tập trung nghiêm trọng vào **Class 5 (người đi bộ)** giảm **−40,2 điểm** (84,5% → 44,3%, chiếm 210/245 TP bị mất) cùng việc tăng gần gấp đôi IDSW; do đó nhóm đề xuất **Rework** mô hình v2 trước khi phát hành, đồng thời **Rework** quy trình đồng bộ sau khoảng đứt ở `sequence_03` và một số lỗi nhãn cục bộ.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = **83,4%** (`5683/6816`), v2 = **79,8%** (`5438/6816`). Chênh lệch = **−3,6 điểm phần trăm** (`−245 TP`). Trên mẫu cố định 40 episode v2 của mã nhóm `NHOMMNH` (trên tổng 1009 episode v2):

| Nguyên nhân | Số episode trong mẫu v2 | Tỉ trọng trên mẫu 40 | Số đã phân loại dùng làm mẫu số |
| --- | ---: | ---: | ---: |
| **MDL** (Mô hình) | 17 | 42,5% | 40 |
| **SNS** (Cảm biến / che khuất) | 10 | 25,0% | 40 |
| **LBL** (Nhãn) | 7 | 17,5% | 40 |
| **PRC** (Quy trình / đồng bộ) | 6 | 15,0% | 40 |

**Giới hạn suy luận:** Mẫu 40 episode được lấy theo cơ chế ưu tiên (tối đa 24 episode `id/cls/yaw/size`, sau đó `miss/fp` ≥ 3 frame) nên **chưa đủ chứng cứ để quy trực tiếp phần trăm chênh lệch recall gộp (−3,6 điểm) theo tỉ trọng 40 episode mẫu**. Tỉ trọng trên chỉ mô tả cơ cấu lỗi trong mẫu v2; phần quy kết suy giảm recall từ v1 sang v2 được chứng minh trực tiếp bằng đối chiếu cùng tập hộp nhãn ở `ket-qua/slices.md` (Class 5 giảm −40,2 điểm, riêng Class 5 có ≥ 20 điểm LiDAR giảm −60,0 điểm từ 95,2% xuống 35,2%).

## Căn cứ sửa nhãn (`ket-qua/fixes.csv` — 30 thao tác)

Mọi thao tác đều dựa trên điểm LiDAR, kích thước ổn định của chính track nhãn và sự nhất quán giữa hướng hộp với vector vận tốc (không sửa nhãn cho khớp v2):
- **Dòng 1–6 (`set_size`):** 6 track xe con bị phình kích thước đột ngột (~1,35×) giữa track; khôi phục về kích thước `(l, w, h)` ở các frame đầu chưa bị trôi của chính track nhãn.
- **Dòng 7–9 (`set_class`):** 3 track có kích thước xe con (`l ≈ 4,2–4,4 m; w ≈ 1,7–1,8 m; h ≈ 1,4–1,6 m`, 58–465 điểm LiDAR) bị gán nhầm Class 2 → sửa về Class 1.
- **Dòng 10–17 (`delete_label`):** 8 track nhãn "ma" có đúng **0 điểm LiDAR trên 100% số frame** (5 frame/track) ở cự ly gần–trung bình (`12,1–24,4 m`, nằm ngoài đợt mất điểm cảm biến `sequence_04` f18–24).
- **Dòng 18 (`merge`):** Hợp nhất 1 cặp track bị tách ID không trùng frame ở `sequence_01`.
- **Dòng 19–30 (`set_yaw`):** 12 frame trên 3 track đang chạy (`8,9–14,1 m/s`, 92–298 điểm LiDAR) có hướng nhãn ngược ~178°–180° so với vector vận tốc và nhảy góc ~179° so với frame liền kề.
- *Khuyến nghị ngoài 30 thao tác:* Lệch đồng bộ toàn cảnh sau `gap = 21` ở `sequence_03` (f22–27) và các cặp hoán đổi ID nhãn (`sequence_01`, `sequence_05`) cần sửa ở bước hậu kiểm pipeline/CVAT.

## Phát hiện chính

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** — Hồi quy nặng Class 5 & co kích thước Class 3, lật yaw Class 4 | Class 5 recall giảm 84,5% (441/522) → 44,3% (231/522), riêng ≥20 điểm LiDAR giảm 95,2% (300/315) → 35,2% (111/315); 17/40 episode mẫu là MDL | Huấn luyện/hiệu chỉnh lại nhánh phát hiện Class 5, hồi quy kích thước Class 3 và góc yaw Class 4 trước khi phát hành | **P0 (Khẩn cấp)** |
| 2 | **MDL** — Tracker v2 tăng gần gấp đôi IDSW | IDSW tăng 49 → 94 (+91,8%); ngay cả `--consecutive-idsw` cũng tăng 27 → 51 (+88,9%); 4/5 episode `id` phía dự đoán trong mẫu là hoán đổi ID của riêng v2 | Kiểm tra lại chi phí ghép (association) và ngưỡng giữ track của tracker v2 | **P0 (Khẩn cấp)** |
| 3 | **PRC** — Lệch đồng bộ sau khoảng đứt `sequence_03` (f22–27) | Recall tại f22 tụt đột ngột từ 96,2% (51/53) xuống 5,7% (2/35) ở cả v1 và v2, FP vọt lên 34, 67 episode chồng nhau; chiếm 5/6 episode PRC trong mẫu | Sửa đồng bộ timestamp–frame qua khoảng đứt (`ego = null`) và tái sinh/khớp lại nhãn đoạn f22–27 của `sequence_03` | **P1 (Cao)** |
| 4 | **SNS** — Mất điểm LiDAR cục bộ & che khuất | Lát `< 8 điểm` recall chỉ 8,2% (73/888) ở v1 và 8,0% (71/888) ở v2; `sequence_04` f18–24 có 12–28 hộp/frame 0 điểm; 10/40 episode mẫu là SNS | Tách riêng lát `< 8 điểm` và đoạn mất cảm biến khi đánh giá mô hình; không phạt detector ở hộp 0 điểm | **P2 (Trung bình)** |
| 5 | **LBL** — Lỗi nhãn cục bộ (phình kích thước, lật yaw 180°, sai class, nhãn 0 điểm) | 7/40 episode mẫu là LBL; nhóm đã định vị và sửa 30 thao tác có căn cứ LiDAR trong `fixes.csv` | Áp dụng kiểm tra tự động trước khi đóng job CVAT (khóa kích thước theo track, kiểm góc yaw theo vận tốc) | **P2 (Trung bình)** |

## Recall có trọng số theo class

Lý do chọn trọng số: ưu tiên an toàn cho nhóm dễ tổn thương (**VRU**): Class 5 (người đi bộ) = **3**, Class 4 (xe hai bánh) = **2**, các lớp ô tô/xe tải Class 1, 2, 3 = **1**. Dùng cùng bộ trọng số và giao thức khớp BEV IoU ≥ 0,3 cho cả v1 và v2:

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | ---: | ---: | ---: | ---: |
| **v1** | 7672 | 9180 | **83,6%** (83,57%) | 83,4% (5683/6816) |
| **v2** | 6993 | 9180 | **76,2%** (76,18%) | 79,8% (5438/6816) |
| **Chênh lệch (v2 − v1)** | **−679** | **0** | **−7,4 điểm (−7,39)** | **−3,6 điểm (−3,60)** |

Khi xét trọng số an toàn VRU, mức suy giảm từ v1 sang v2 **tăng hơn gấp đôi** (từ −3,6 điểm lên **−7,4 điểm**), phơi bày rủi ro an toàn nghiêm trọng mà recall thường đã làm mờ đi. **IDSW (báo riêng):** tăng từ **49** (v1) lên **94** (v2), tức **+45 lần (+91,8%)**.

## Quyết định: **Rework** — điều kiện chi tiết xem trong `ket-qua/decision.md`

- **Mô hình v2:** **Rework** (chặn phát hành; giữ v1). Chỉ cho phép tái đánh giá khi Recall Class 5 (≥ 20 điểm LiDAR) đạt ≥ 90% và IDSW gộp ≤ 55.
- **Quy trình dữ liệu `sequence_03` (f22–27):** **Rework** khâu đồng bộ sau khoảng đứt trước khi đưa vào tập kiểm thử chuẩn.
- **Bộ nhãn (tổng thể):** **Rework cục bộ** (áp dụng 30 thao tác đã kiểm chứng trong `fixes.csv` và kiểm tra tự động kích thước/hướng/nhãn 0 điểm).
