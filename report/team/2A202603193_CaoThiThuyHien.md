# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603193
- **Họ và tên:** Cao Thị Thúy Hiền
- **Mã nhóm và vai trò:** `NHOMMNH` — `P3` (Trưởng sửa nhãn: dẫn T5) kiêm `P4` (Trưởng báo cáo: dẫn T6)

## Việc đã thực hiện

- **T4 (Phân loại & phản biện chéo):** Phân loại 13 episode và phản biện chéo 5 episode trong `ket-qua/triage.json`, tập trung kiểm chứng các episode `LBL` (kích thước trôi, hướng lật 180°, sai class).
- **T5 (Trưởng sửa nhãn):** Rà soát lỗi nhãn có bằng chứng vật lý/LiDAR rõ ràng trên 5 sequence, lập và kiểm định hợp lệ tuần tự 30/30 thao tác (6 `set_size`, 3 `set_class`, 8 `delete_label`, 1 `merge`, 12 `set_yaw`) trong `ket-qua/fixes.csv` (tag `fixes-d28`).
- **T6 (Trưởng báo cáo):** Tính toán Recall có trọng số theo class (VRU: Class 5 = 3, Class 4 = 2, Class 1–3 = 1; giảm −7,4 điểm từ 83,6% xuống 76,2%), biên soạn báo cáo một trang `report/team/group_report.md`, bảng quyết định `ket-qua/decision.md` và bộ 5 slide trình bày `ket-qua/present.pdf`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:** Kiểm chứng toàn bộ 30 thao tác trong `ket-qua/fixes.csv` theo đúng quy tắc tuần tự của `error_triage.html` (đảm bảo track tồn tại, frame hợp lệ, không trùng frame khi `merge`, góc yaw trong `±2π`) và đối chiếu căn cứ LiDAR/vận tốc độc lập thay vì sao chép hộp dự đoán của v2 (ví dụ `set_size` lấy từ các frame đầu ổn định của chính track nhãn, `set_yaw` kiểm theo góc lệch > 175° so với vector vận tốc).
- **Điều đã học:** Sửa nhãn trung thực phải dựa trên bằng chứng cảm biến và vật lý chuyển động, tuyệt đối không sửa nhãn để chiều theo mô hình v2 (như các xe buýt Class 3 bị v2 co chiều dài từ ~12 m xuống ~7,5 m). Đồng thời, việc áp dụng trọng số an toàn theo class giúp phản ánh đúng mức độ rủi ro thực tế khi ra quyết định Rework thay vì chỉ nhìn recall gộp.
