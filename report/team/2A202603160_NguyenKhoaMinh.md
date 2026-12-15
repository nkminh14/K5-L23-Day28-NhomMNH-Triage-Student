# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603160
- **Họ và tên:** Nguyễn Khoa Minh
- **Mã nhóm và vai trò:** `NHOMMNH` — `P1` (Trưởng đánh giá: dẫn T2–T3) kiêm `P5` (Điều phối)

## Việc đã thực hiện

- **T1 (Khởi động & điều phối):** Khởi tạo phân công vai trò và mã nhóm `NHOMMNH` trong `TEAM.md`; kiểm tra dữ liệu đầu vào bằng `python check_setup.py --pack data` đạt `"Sẵn sàng."`.
- **T2 (Tái lập số liệu):** Chạy `evalkit` cho cả v1 và v2 trên 5 sequence, kiểm tra độ nhạy với `--iou 0.5` và `--consecutive-idsw`, hoàn thiện `ket-qua/metrics_repro.md`.
- **T3 (Cắt lát & phân tích thời gian):** Xây dựng bảng cắt lát theo khoảng cách, class 1–5, mật độ điểm LiDAR, khoảng đứt dữ liệu và đột biến theo thời gian trong `ket-qua/slices.md`.
- **T4 (Phân loại & phản biện chéo):** Phân loại 14 episode trong mẫu 40 episode và phản biện chéo 6 episode cùng các thành viên; rà soát quy định bảo mật dữ liệu VinFast (không commit dữ liệu thô, không chụp BEV/heatmap vào báo cáo) và tạo các mốc commit + tag `fixes-d28`, `nop-d28`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:** Kiểm chứng lại tuyên bố "v2 giảm nhẹ recall do nhãn" bằng cách cắt lát Class 5 kết hợp mật độ điểm LiDAR (`cls == 5` và `n_points >= 20`) trên cùng tập hộp nhãn cho v1 và v2 bằng `evalkit`. Kết quả cho thấy Recall rơi từ **95,2% (300/315)** xuống **35,2% (111/315)** (−60,0 điểm), và thử siết ngưỡng `--iou 0.5` vẫn giữ nguyên mức giảm chung −3,5 điểm.
- **Điều đã học:** Một chỉ số gộp duy nhất (Recall −3,6 điểm) có thể che khuất hoàn toàn một lỗi hồi quy nghiêm trọng ở nhóm dễ tổn thương (Class 5 giảm −40,2 điểm, chiếm 210/245 TP bị mất). Ngoài ra, việc đối chiếu cùng một frame giữa v1 và v2 giúp tách nhanh hồi quy mô hình (MDL) khỏi lỗi đồng bộ quy trình (PRC ở `sequence_03` f22–27) và lỗi cảm biến (SNS ở `sequence_04` f18–24).
