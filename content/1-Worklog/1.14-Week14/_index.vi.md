---
title: "Worklog Tuần 14"
date: 2026-12-28
weight: 14
chapter: false
pre: " <b> 1.14. </b> "
---

### Mục tiêu tuần 14

Tích hợp đăng nhập vào ứng dụng web và hoàn thành phần demo của Workshop.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | **Phát triển** tính năng đăng nhập bằng Amazon Cognito. | 28/12/2026 | 28/12/2026 | [app](https://github.com/magi-aws/app) |
| 3 | **Tìm hiểu** cách dịch vụ sinh mã gửi yêu cầu đến endpoint của Amazon SageMaker. | 29/12/2026 | 29/12/2026 | [multi-agent-system](https://github.com/magi-aws/multi-agent-system) |
| 4 | **Kiểm thử** việc sinh mã S3 khi đổi Region từ Singapore sang Tokyo. | 30/12/2026 | 30/12/2026 | [multi-agent-system](https://github.com/magi-aws/multi-agent-system) |
| 5 | **Chạy** pipeline tạo hạ tầng trên GitHub Actions và hoàn thành phần Workshop. | 31/12/2026 | 31/12/2026 | [infra](https://github.com/magi-aws/infra) |

### Kết quả đạt được tuần 14

* **Đăng nhập** – Ứng dụng web đã có đăng ký, đăng nhập và đăng xuất bằng Amazon Cognito.
* **Đổi Region** – Khi đổi từ Singapore sang Tokyo, code chỉ thay Region. Phần chặn truy cập public và versioning vẫn giữ nguyên.
* **Tạo hạ tầng bằng pipeline** – Em chạy workflow trên GitHub Actions để tạo server, mạng và S3 bucket trên AWS, dùng xong thì xóa cũng bằng workflow đó.
* **Demo hoàn chỉnh** – Từ một câu yêu cầu, em nhận được sơ đồ, code Terraform và CloudFormation. Các bước nằm trong phần [Workshop](../../5-workshop/).
