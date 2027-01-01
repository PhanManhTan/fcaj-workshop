---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Triển khai website tĩnh trên Amazon S3.
* Kết nối ứng dụng trên EC2 với cơ sở dữ liệu MySQL trong Amazon RDS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tạo S3 bucket và tải tệp lên. <br> - Xác định object key của từng tệp. | 12/10/2026 | 12/10/2026 | <https://000057.awsfcaj.com/> |
| 3 | - Cấu hình website tĩnh trên S3. <br> - Kiểm tra trang mặc định, quyền đọc và website endpoint. | 13/10/2026 | 13/10/2026 | <https://000057.awsfcaj.com/> |
| 4 | - Tìm hiểu DB instance, database engine và DB subnet group trong RDS. | 14/10/2026 | 14/10/2026 | <https://000005.awsfcaj.com/> |
| 5 | - Khởi tạo MySQL trên RDS. <br> - Chọn cấu hình máy, dung lượng và security group. | 15/10/2026 | 15/10/2026 | <https://000005.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html> |
| 6 | - Kết nối từ EC2 đến RDS qua cổng MySQL. <br> - Chạy truy vấn thử. | 16/10/2026 | 16/10/2026 | <https://000005.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

* Em phân biệt được dữ liệu nên lưu dưới dạng tệp trên S3 với dữ liệu cần truy vấn bằng SQL trên RDS.
* **Amazon S3** – S3 lưu tệp dưới dạng đối tượng trong bucket. Mỗi đối tượng có một khóa để ứng dụng truy xuất nội dung.
* **Amazon RDS** – Ứng dụng kết nối đến cơ sở dữ liệu qua tên DNS và cổng dịch vụ. Với cơ sở dữ liệu riêng tư, có thể giới hạn kết nối theo security group của máy chủ ứng dụng.
* **Ví dụ – Website bán hàng** <br> S3 lưu ảnh sản phẩm. Ứng dụng trên EC2 truy vấn giá và số lượng tồn kho từ MySQL trên RDS. Trình duyệt chỉ cần kết nối đến ứng dụng.

![Một máy EC2 ở public subnet kết nối đến MySQL trên RDS ở private subnet trong cùng VPC.](../../../images/1-Worklog/ec2-mysql.png)
