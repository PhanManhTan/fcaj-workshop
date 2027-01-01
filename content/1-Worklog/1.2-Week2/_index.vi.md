---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Thiết kế mạng VPC có subnet công khai và riêng tư.
* Khởi tạo máy EC2 và kiểm tra các quy tắc cho phép kết nối SSH.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chia dải IPv4 của VPC thành các khối CIDR cho public subnet và private subnet. | 05/10/2026 | 05/10/2026 | <https://000003.awsfcaj.com/> |
| 3 | - Kiểm tra route table và tuyến mặc định đến Internet Gateway. | 06/10/2026 | 06/10/2026 | <https://000003.awsfcaj.com/> |
| 4 | - Chọn cấu hình EC2 <br> &emsp; + AMI và instance type <br> &emsp; + Ổ đĩa EBS | 07/10/2026 | 07/10/2026 | <https://000004.awsfcaj.com/> |
| 5 | - Khởi tạo máy EC2 Linux. <br> - Chọn subnet, IP công cộng và security group. | 08/10/2026 | 08/10/2026 | <https://000004.awsfcaj.com/> |
| 6 | - Kết nối SSH bằng key pair. <br> - Kiểm tra quy tắc inbound và outbound của security group và network ACL. | 09/10/2026 | 09/10/2026 | <https://000004.awsfcaj.com/><br><https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html> |

### Kết quả đạt được tuần 2:

* Em có thể lần theo đường đi của một kết nối SSH để kiểm tra route table, security group và network ACL.
* **Instance type** – Loại máy EC2 xác định số vCPU, dung lượng bộ nhớ và hiệu năng mạng khả dụng.
* **Inbound và outbound** – Quy tắc inbound xác định nguồn được phép kết nối đến máy. Quy tắc outbound xác định đích mà máy được phép kết nối tới. Với TCP và UDP, cả hai đều xét cổng đích.
* **Security group (stateful)** – Áp dụng cho giao diện mạng của máy EC2 và chỉ có quy tắc cho phép. Khi một kết nối được phép, lưu lượng phản hồi tự động được cho qua.
* **Network ACL (stateless)** – Lọc lưu lượng ở ranh giới subnet bằng quy tắc cho phép hoặc từ chối. Chiều yêu cầu và chiều phản hồi được đánh giá độc lập.
* **Ví dụ – Kết nối SSH** <br> Giả sử máy khách dùng cổng tạm 51000 để kết nối đến cổng 22 của EC2. Security group chỉ cần quy tắc inbound cho phép TCP 22 từ IP của máy khách. Network ACL cần cho phép cả TCP 22 chiều vào và TCP 51000 chiều ra về máy khách.

![Lưu lượng vào đi qua network ACL của subnet trước khi tới security group của EC2.](../../../images/1-Worklog/security-group-network-acl.png)
