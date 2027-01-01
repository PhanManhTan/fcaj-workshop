---
title: "Pipeline tạo hạ tầng"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Hạ tầng nằm trong repo [magi-aws/infra](https://github.com/magi-aws/infra). Mỗi thành phần có một file CloudFormation và một workflow riêng trên GitHub Actions.

## 1. GitHub vào AWS bằng IAM role

GitHub Actions mượn tạm một IAM role qua OIDC nên không cần lưu access key. Role này chỉ dùng được từ nhánh `main` và môi trường `production` của repo.

![github-access-prod](../../../images/5-Workshop/run/access-stack.png)

## 2. Các workflow

| Workflow | Tài nguyên |
| --- | --- |
| App - Network | VPC, Security group |
| App - Storage | S3 bucket |
| App - Database | Amazon RDS, Secrets Manager |
| App - Images | Amazon ECR |
| App - Load Balancer | Load Balancer, Target group |
| App - Sign-in | Amazon Cognito |
| App - IAM roles | IAM roles |
| App - Servers | Amazon EC2, Auto Scaling group |
| App - Containers | Amazon ECS |
| LLM - Storage | S3 buckets |
| LLM - IAM role | IAM role |

Các workflow độc lập với nhau. Sửa thành phần nào thì em chỉ chạy lại workflow đó.

Với từng workflow, em bấm **Run workflow**, chọn `plan` để xem trước rồi `apply` để tạo. Em chạy ở Region Sydney.

![Các lượt apply](../../../images/5-Workshop/run/apply-runs.png)

Mỗi lượt chạy kiểm tra template, liệt kê thay đổi, tạo tài nguyên rồi in kết quả.

![App - Network](../../../images/5-Workshop/run/run-network.png)

## 3. Các stack trên CloudFormation

![CloudFormation](../../../images/5-Workshop/run/stacks.png)

[Tiếp theo – Hạ tầng App](../5.3-app/)
