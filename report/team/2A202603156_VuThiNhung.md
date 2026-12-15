# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603156
- **Họ và tên:** Vũ Thị Nhung
- **Mã nhóm và vai trò:** `NHOMMNH` — `P2` (Trưởng phân loại: dẫn T4)

## Việc đã thực hiện

- **T3 (Hỗ trợ kiểm chứng lát cắt):** Đối chiếu số lượng episode đồng thời theo frame giữa `sequence_03` (đỉnh 67 episode tại f22) và `sequence_04` (đỉnh 40 episode tại f23) để xác nhận phân biệt PRC và SNS trong `ket-qua/slices.md`.
- **T4 (Trưởng phân loại):** Xuất mẫu cố định 40 episode theo mã nhóm `NHOMMNH` (`ket-qua/sample40.json`), trực tiếp phân loại 13 episode, phản biện chéo 6 episode (đặc biệt các episode `id` phía dự đoán và `size`/`yaw`), hợp nhất và kiểm tra đủ 40/40 mục có mã nguyên nhân gốc hợp lệ cùng bằng chứng chứa số đo cụ thể trong `ket-qua/triage.json`.
- **T6 (Phối hợp báo cáo):** Tổng hợp phân bố 4 nguyên nhân gốc trong mẫu 40 episode (17 MDL, 10 SNS, 7 LBL, 6 PRC) và nêu giới hạn suy luận vào `report/team/group_report.md`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:** Kiểm chứng chéo các episode loại `id` (16/40 mục trong mẫu) bằng cách so sánh trực tiếp lịch sử ghép ID trên cùng track nhãn giữa v1 và v2 kết hợp tọa độ ngang của nhãn. Qua đó tách rõ 4 vụ hoán đổi ID do riêng tracker v2 (`MDL`), các vụ đổi ID sau đoạn 0 điểm LiDAR (`SNS`), vụ đổi ID ngay tại khoảng đứt (`PRC`), và các vụ hoán đổi tọa độ giữa 2 track nhãn (`LBL`).
- **Điều đã học:** Tuyệt đối không được gán nguyên nhân hàng loạt theo loại episode (ví dụ cùng là `id` nhưng xuất hiện đủ cả 4 nguyên nhân MDL, SNS, LBL, PRC; cùng là `yaw` nhưng có trường hợp do v2 lật ngược trên Class 4 trong khi trường hợp khác do nhãn lật ngược vận tốc trên Class 1). Làm việc theo đơn vị episode kèm số đo đa chiều (điểm LiDAR, vận tốc, v1 vs v2) cho kết luận có thể kiểm chứng được.
