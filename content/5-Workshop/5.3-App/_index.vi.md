---
title: "Hạ tầng App"
date: 2026-12-21
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## 1. Network

| Thành phần | Cấu hình |
| --- | --- |
| VPC | 10.20.0.0/16 |
| Availability Zone | 2 zone, mỗi zone có 1 public subnet và 1 private subnet |
| Đường ra internet | Chỉ public subnet |
| Security group | Load Balancer nhận web từ ngoài. Server chỉ nhận từ Load Balancer. Database chỉ nhận từ server |

[`stacks/app/network.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/network.yml)

![VPC](../../../images/5-Workshop/run/vpc.png)

![Security group](../../../images/5-Workshop/run/security-groups.png)

## 2. Storage

| Thành phần | Cấu hình |
| --- | --- |
| Amazon S3 | Bucket chứa code được tạo ra |
| Truy cập public | Chặn hết |
| Mã hóa | AES-256 |
| Versioning | Bật |

[`stacks/app/storage.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/storage.yml)

![S3 bucket](../../../images/5-Workshop/run/s3.png)

## 3. Database

| Thành phần | Cấu hình |
| --- | --- |
| Amazon RDS | PostgreSQL 17, db.t4g.micro |
| Multi-AZ | Bật, có bản dự phòng ở zone thứ hai |
| Vị trí | Private subnet, không có địa chỉ public |
| Kết nối | Bắt buộc mã hóa TLS |
| Mật khẩu | AWS tạo và giữ trong Secrets Manager |
| Backup | 7 ngày |

[`stacks/app/database.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/database.yml)

![Amazon RDS](../../../images/5-Workshop/run/rds.png)

![Secrets Manager](../../../images/5-Workshop/run/secrets.png)

## 4. Images

| Thành phần | Cấu hình |
| --- | --- |
| Amazon ECR | Repository riêng cho frontend, backend và engine |
| Tag | Không cho ghi đè |
| Quét lỗ hổng | Mỗi lần đẩy image |

[`stacks/app/images.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/images.yml)

![Amazon ECR](../../../images/5-Workshop/run/ecr.png)

## 5. Load Balancer

| Thành phần | Cấu hình |
| --- | --- |
| Application Load Balancer | Đặt ở 2 public subnet |
| Target group | Port 8080 trên từng server |
| Health check | `/healthz`, mỗi 15 giây |

[`stacks/app/loadbalancer.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/loadbalancer.yml)

![Load Balancer](../../../images/5-Workshop/run/alb.png)

![Target group](../../../images/5-Workshop/run/targets.png)

## 6. Sign-in

| Thành phần | Cấu hình |
| --- | --- |
| Amazon Cognito | Đăng nhập bằng email |
| Mật khẩu | Tối thiểu 12 ký tự, có chữ hoa, chữ thường và số |
| Xác thực 2 bước | Người dùng có thể tự bật |
| Nhóm quản trị | `admins` |

[`stacks/app/signin.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/signin.yml)

![Amazon Cognito](../../../images/5-Workshop/run/cognito.png)

## 7. IAM roles

| Thành phần | Cấu hình |
| --- | --- |
| Role: server | Tham gia cụm ECS và mở Session Manager |
| Role: start | Lấy image, đọc secret, ghi log khi container khởi động |
| Role: app | Đọc và lưu code trong đúng một S3 bucket |

[`stacks/app/iam.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/iam.yml)

![IAM roles](../../../images/5-Workshop/run/iam-roles.png)

## 8. Servers

| Thành phần | Cấu hình |
| --- | --- |
| Amazon ECS | Cụm chạy trên EC2 |
| Auto Scaling group | 2 đến 3 server t3.small, trải trên 2 zone |
| Thay server hỏng | Tự tạo server mới |
| CloudWatch | Giữ log 14 ngày |

[`stacks/app/servers.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/servers.yml)

![Amazon EC2](../../../images/5-Workshop/run/ec2.png)

![Auto Scaling group](../../../images/5-Workshop/run/asg.png)

## 9. Containers

| Thành phần | Cấu hình |
| --- | --- |
| Mỗi server chạy | Frontend, Backend, Engine, Terraform MCP |
| Số bản chạy | 2, tăng lên 3 khi CPU trung bình vượt 60% |
| Bản mới bị lỗi | ECS tự quay về bản trước |
| Mô hình ngôn ngữ | Dùng câu trả lời mẫu vì chưa có LLM endpoint |

[`stacks/app/containers.yml`](https://github.com/magi-aws/infra/blob/main/stacks/app/containers.yml)

![Amazon ECS](../../../images/5-Workshop/run/ecs.png)

![Web app](../../../images/5-Workshop/run/app-live.png)

[Tiếp theo – Hạ tầng LLM](../5.4-llm/)
