---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Đóng gói ứng dụng bằng Docker và lưu image trên Amazon ECR.
* So sánh cách chạy task ECS trên EC2 và Fargate.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chọn image nền và viết Dockerfile để đóng gói ứng dụng. | 23/11/2026 | 23/11/2026 | <https://000015.awsfcaj.com/> |
| 3 | - Chạy container từ Docker image và ánh xạ cổng ứng dụng. | 24/11/2026 | 24/11/2026 | <https://000015.awsfcaj.com/> |
| 4 | - Tạo ECR repository. <br> - Gắn tag và đẩy image lên kho. | 25/11/2026 | 25/11/2026 | <https://000016.awsfcaj.com/> |
| 5 | - Tìm hiểu cách ECS cluster, task definition, task và service phối hợp khi triển khai. | 26/11/2026 | 26/11/2026 | <https://000016.awsfcaj.com/><br><https://aws.amazon.com/blogs/containers/gradual-deployments-in-amazon-ecs-with-linear-and-canary-strategies/><br>[Sơ đồ AWS](https://aws.amazon.com/blogs/containers/a-deep-dive-into-resilience-and-availability-on-amazon-elastic-container-service/) |
| 6 | - So sánh cách cấp phát tài nguyên và quản lý máy chủ trên EC2 và Fargate. | 27/11/2026 | 27/11/2026 | <https://000067.awsfcaj.com/> |

### Kết quả đạt được tuần 9:

* Em nắm được quy trình từ lúc đóng gói ứng dụng đến khi ECS thay thế các task đang chạy.
* **Amazon ECR** – ECR lưu container image trong repository. Mỗi bản phát hành có thể dùng một tag riêng để xác định image cần triển khai.
* **ECS task và service** – Task definition mô tả image, tài nguyên và cổng cần dùng. Mỗi task là một lần chạy theo định nghĩa đó. ECS service duy trì số task mong muốn khi dùng chế độ Replica.
* **EC2 và Fargate** – Với EC2, nhóm vận hành quản lý các máy chủ chạy container. Với Fargate, AWS quản lý máy chủ và nhóm cấu hình tài nguyên cho từng task.
* **Ví dụ – Cập nhật ứng dụng** <br> Nhóm đẩy image mới lên ECR, tạo bản sửa đổi của task definition và cập nhật ECS service. Khi triển khai cuốn chiếu, ECS thay dần các task cũ bằng task mới.

![Amazon ECS phân bổ ba task lên các máy EC2 ở ba Availability Zone, mỗi vùng chạy một task.](../../../images/1-Worklog/ecs-tasks.png)
