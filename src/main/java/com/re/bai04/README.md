# Phân tích: Sự khác biệt về cấu hình Log giữa môi trường DEV và PROD

Việc tách biệt cấu hình log cho từng môi trường (sử dụng Spring Profiles) giải quyết hai bài toán hoàn toàn khác nhau giữa quá trình Phát triển (Development) và Vận hành (Production):

### 1. Môi trường DEV (Development)
* **Mục đích chính:** Giúp Lập trình viên dễ dàng theo dõi luồng đi của code, debug tính năng và bắt lỗi ngay lập tức trong quá trình code.
* **Hình thức ra log:** In trực tiếp ra **Console** (Màn hình Terminal của IDE). Không cần lưu file vì dev thường tắt/mở app liên tục, lưu file sẽ làm rác máy cá nhân.
* **Mức độ Log (Level):** Thường để mức **DEBUG** (hoặc TRACE). Mức này cho phép in ra cả các câu lệnh SQL chi tiết, các gói tin HTTP request/response để tiện dò lỗi.

### 2. Môi trường PROD (Production)
* **Mục đích chính:** Lưu vết lịch sử chạy thực tế để phục vụ điều tra sự cố (Troubleshooting) và giám sát hệ thống trong thời gian dài mà không làm ảnh hưởng đến hiệu năng.
* **Hình thức ra log:** Lưu ra **File** (`app.log`). Đồng thời áp dụng cơ chế **Rolling & Rotation**:
    - Cắt file khi đạt dung lượng cố định (ví dụ: 10MB) để tránh việc file quá lớn không thể mở/đọc được.
    - Tự động nén thành file `.gz` hoặc `.zip` để tiết kiệm dung lượng ổ cứng Server.
    - Giới hạn thời gian lưu trữ (30 ngày) và tự động xóa log cũ để bảo vệ tài nguyên đĩa cứng.
* **Mức độ Log (Level):** Để từ mức **INFO** trở lên. Tuyệt đối KHÔNG để mức `DEBUG` trên Prod vì lượng log sinh ra sẽ cực kỳ khổng lồ, gây nghẽn I/O và làm đầy ổ cứng Server chỉ trong vài giờ.