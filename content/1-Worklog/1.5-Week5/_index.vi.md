---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tìm hiểu cách Application Load Balancer phân phối yêu cầu giữa các máy EC2.
* So sánh cách điều chỉnh số máy theo lịch và theo mức sử dụng CPU.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tạo launch template dùng chung AMI, instance type và security group cho EC2. | 26/10/2026 | 26/10/2026 | <https://000006.awsfcaj.com/> |
| 3 | - Đăng ký EC2 vào target group. <br> - Kiểm tra trạng thái từng máy bằng health check. | 27/10/2026 | 27/10/2026 | <https://000006.awsfcaj.com/> |
| 4 | - Cấu hình listener và quy tắc định tuyến HTTP trên Application Load Balancer. | 28/10/2026 | 28/10/2026 | <https://000006.awsfcaj.com/><br>[Sơ đồ AWS](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) |
| 5 | - Đặt số máy tối thiểu, mong muốn và tối đa cho Auto Scaling group. | 29/10/2026 | 29/10/2026 | <https://000006.awsfcaj.com/><br><https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html> |
| 6 | - So sánh mở rộng theo lịch với target tracking theo mức sử dụng CPU. | 30/10/2026 | 30/10/2026 | <https://000006.awsfcaj.com/> |

### Kết quả đạt được tuần 5:

* Em phân biệt được cách ALB điều phối yêu cầu và cách Auto Scaling điều chỉnh số máy phục vụ.
* **Application Load Balancer** – Quy tắc của listener xác định nhóm đích nhận yêu cầu. ALB kiểm tra định kỳ để xác định máy nào sẵn sàng nhận lưu lượng.
* **Auto Scaling group** – Nhóm duy trì số máy mong muốn trong giới hạn tối thiểu và tối đa. Có thể điều chỉnh số máy theo lịch hoặc theo một chỉ số tải như mức sử dụng CPU trung bình.
* **Ví dụ – Mở đăng ký trực tuyến** <br> Có thể đặt lịch tăng số máy mong muốn từ 4 lên 6 trước giờ mở đăng ký. ALB bắt đầu chuyển yêu cầu đến các máy mới sau khi chúng vượt qua bước kiểm tra tình trạng.

![Application Load Balancer ở hai subnet công khai chuyển yêu cầu tới các máy EC2 thuộc một nhóm Auto Scaling ở hai subnet riêng.](../../../images/1-Worklog/auto-scaling.png)
