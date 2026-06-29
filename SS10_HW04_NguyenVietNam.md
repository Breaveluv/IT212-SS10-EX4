# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## 1. Thiết kế Prompt cho Antigravity

```text
Vai trò: Bạn là một Chuyên gia Kiến trúc Hệ thống (Solution Architect).

Mục tiêu: Hãy xây dựng bảng Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống Guai-api (Dự án Shop AI) để chuẩn bị cho các chiến dịch traffic lớn (Mega Sale).

Ngữ cảnh: Hệ thống sử dụng Java Spring Boot, cơ sở dữ liệu MySQL, và cơ chế xác thực JWT. Chúng tôi cần đảm bảo tính ổn định, tốc độ và bảo mật khi lượng người dùng truy cập đồng thời tăng đột biến.

Ràng buộc kỹ thuật cụ thể:
1. Response Time: Đặc tả thời gian phản hồi tối đa cho các API tra cứu sản phẩm (Product Search/List).
2. Database Performance: Đề xuất chiến lược Indexing cho MySQL để tối ưu hóa các truy vấn tìm kiếm và lọc sản phẩm.
3. Security & Latency (JWT): Quy định về độ trễ của quá trình xác thực JWT (Token Validation) và các biện pháp an toàn bảo mật (như độ dài key, thuật toán mã hóa).

Định dạng: Trình bày kết quả dưới dạng bảng Markdown Table gồm các cột: Phân loại, Chỉ tiêu kỹ thuật (KPI), Giải pháp/Chi tiết thực hiện.
```

## 2. Bảng tài liệu NFR do AI sinh ra

| Phân loại | Chỉ tiêu kỹ thuật (KPI) | Giải pháp / Chi tiết thực hiện |
|-----------|------------------------|-------------------------------|
| **Hiệu năng (Performance)** | Thời gian phản hồi API tra cứu sản phẩm < 200ms (cho 95% request). | - Sử dụng Redis Caching cho các kết quả tìm kiếm phổ biến.<br>- Áp dụng Pagination (phân trang) bắt buộc ở mức database.<br>- Tối ưu hóa DTO để chỉ trả về các field cần thiết. |
| **Cơ sở dữ liệu (Database)** | Thời gian thực thi Query < 50ms cho các tác vụ đọc (Read). | - **Indexing Strategy:** Đánh chỉ mục (B-Tree Index) cho các cột thường xuyên lọc: `category_id`, `brand_id`, `status`.<br>- Sử dụng **Full-text Search Index** cho cột `product_name`.<br>- Tránh sử dụng `SELECT *`, chỉ select các cột có trong Index (Covering Index). |
| **Bảo mật & Độ trễ (Security/JWT)** | Thời gian xác thực JWT < 30ms trên mỗi request. | - **Thuật toán:** Sử dụng HS256 với Secret Key tối thiểu 256-bit hoặc RS256 để tăng tính an toàn.<br>- **Validation:** Thực hiện kiểm tra signature và expiration date ngay tại bộ lọc bảo mật (Security Filter) ở bộ nhớ (In-memory), tránh truy vấn DB để verify token trừ khi cần kiểm tra blacklist. |
| **Khả năng mở rộng (Scalability)** | Hỗ trợ tối thiểu 5.000 Concurrent Users. | - Triển khai Load Balancing (Nginx/Gateway).<br>- Cấu hình Connection Pool (HikariCP) tối ưu để không bị nghẽn kết nối MySQL khi traffic tăng cao. |
| **Độ tin cậy (Reliability)** | Tỉ lệ lỗi (Error Rate) < 0.1% trong điều kiện tải cao. | - Áp dụng cơ chế Circuit Breaker (Resilience4j) để ngắt các service bị lỗi, tránh sụp đổ dây chuyền.<br>- Hệ thống Log tập trung (ELK Stack) để giám sát và phản ứng nhanh với lỗi. |
