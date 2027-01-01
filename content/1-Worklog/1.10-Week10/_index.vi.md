---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Truy cập EC2 qua Session Manager và kết nối đến S3 từ subnet riêng tư.
* Phân biệt lỗi kết nối mạng với lỗi phân quyền truy cập S3.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra SSM Agent và IAM role để kết nối EC2 qua Session Manager. | 30/11/2026 | 30/11/2026 | <https://000058.awsfcaj.com/> |
| 3 | - Tìm hiểu cách EC2 dùng instance profile và IAM role để truy cập S3. | 01/12/2026 | 01/12/2026 | <https://000048.awsfcaj.com/> |
| 4 | - Kiểm tra tuyến từ private subnet đến S3 qua gateway endpoint. | 02/12/2026 | 02/12/2026 | <https://000111.awsfcaj.com/> |
| 5 | - So sánh gateway endpoint và interface endpoint. <br> - Kiểm tra endpoint policy. | 03/12/2026 | 03/12/2026 | <https://000111.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html> |
| 6 | - Đọc VPC Flow Logs để xác định IP, cổng và trạng thái ACCEPT hoặc REJECT. | 04/12/2026 | 04/12/2026 | <https://000074.awsfcaj.com/> |

### Kết quả đạt được tuần 10:

* Em biết cách phân biệt lỗi định tuyến với lỗi thiếu quyền khi EC2 truy cập S3.
* **S3 gateway endpoint** – AWS thêm tuyến đến S3 vào các bảng định tuyến được chọn. Máy EC2 trong VPC có thể truy cập S3 cùng Region mà không cần NAT Gateway cho lưu lượng này.
* **Interface endpoint** – Sử dụng giao diện mạng có địa chỉ IP riêng trong subnet. Với kết nối mạng và DNS phù hợp, máy tại doanh nghiệp cũng có thể truy cập S3 qua endpoint này.
* **VPC Flow Logs** – ACCEPT và REJECT cho biết lưu lượng IP được phép đi qua hay bị chặn. Quyền đọc tệp trên S3 còn phụ thuộc vào các chính sách truy cập.
* **Ví dụ – Kiểm tra kết nối S3** <br> Khi kết nối hết thời gian chờ, em kiểm tra DNS, bảng định tuyến và nhật ký mạng. Nếu S3 trả về AccessDenied, em kiểm tra quyền của role, bucket policy và endpoint policy.

![Ứng dụng trong VPC đi qua gateway endpoint. Máy tại doanh nghiệp đi qua VPN hoặc Direct Connect đến interface endpoint.](../../../images/1-Worklog/s3-private-access.png)
