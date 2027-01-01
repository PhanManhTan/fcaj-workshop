---
title: "Worklog Tuần 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Làm quen với lộ trình FCAJ và các nhóm dịch vụ AWS.
* Thiết lập tài khoản, theo dõi chi phí và phân quyền bằng IAM.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tham dự buổi khởi động FCAJ Buildrathon 2026 cùng CMC Global. | 26/09/2026 | 26/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu lộ trình học và yêu cầu của chương trình FCAJ. | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu các nhóm dịch vụ AWS <br> &emsp; + Điện toán và lưu trữ <br> &emsp; + Mạng và cơ sở dữ liệu | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Thiết lập tài khoản AWS. <br> - Làm quen với AWS Management Console và cách chọn Region. | 30/09/2026 | 30/09/2026 | <https://000001.awsfcaj.com/> |
| 5 | - Tạo ngân sách tháng với AWS Budgets. <br> - Đặt ngưỡng cảnh báo qua email. | 01/10/2026 | 01/10/2026 | <https://000007.awsfcaj.com/> |
| 6 | - Tìm hiểu AWS Identity and Access Management (IAM). <br> - Phân biệt user, group, role và policy. | 02/10/2026 | 02/10/2026 | <https://000002.awsfcaj.com/><br><https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |

### Kết quả đạt được tuần 1:

* Em biết cách đặt cảnh báo chi phí và chọn giữa IAM group và IAM role khi cấp quyền.
* **AWS Budgets** – Có thể đặt cảnh báo khi chi phí thực tế hoặc dự báo vượt ngưỡng. Riêng thông báo qua email không tự dừng tài nguyên.
* **IAM user và user group** – Mỗi user đại diện cho một danh tính trong tài khoản AWS. Chính sách gắn với nhóm áp dụng cho mọi user trong nhóm.
* **IAM role** – Role là một danh tính IAM có các quyền riêng. Khi đảm nhận role, người dùng hoặc dịch vụ nhận thông tin xác thực tạm thời cho phiên làm việc.
* **IAM policy** – Chính sách chỉ rõ hành động, tài nguyên và điều kiện áp dụng. Với cùng một yêu cầu, quy tắc từ chối rõ ràng (Deny) được ưu tiên hơn quy tắc cho phép (Allow).
* **Ví dụ – Phân quyền theo nhóm** <br> Nhóm kiểm thử cần xem danh sách máy EC2. Có thể cấp quyền liệt kê máy cho cả nhóm và giữ quyền dừng máy cho nhóm vận hành.

![IAM user nhận quyền truy cập EC2 và S3 từ policy gắn với nhóm hoặc gắn trực tiếp.](../../../images/1-Worklog/iam-group-policy.png)
