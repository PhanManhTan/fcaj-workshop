---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Xây dựng kế hoạch sao lưu và kiểm tra khả năng phục hồi dữ liệu.
* Đối chiếu RPO và RTO với yêu cầu của ứng dụng khi ôn tập kiến trúc AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lập kế hoạch sao lưu với AWS Backup. <br> - Chọn lịch chạy và thời gian lưu giữ. | 14/12/2026 | 14/12/2026 | <https://000013.awsfcaj.com/> |
| 3 | - Chọn điểm khôi phục và kiểm tra dữ liệu sau khi phục hồi. | 15/12/2026 | 15/12/2026 | <https://000013.awsfcaj.com/> |
| 4 | - Phân biệt mức mất dữ liệu cho phép (RPO) và thời gian phục hồi (RTO). | 16/12/2026 | 16/12/2026 | <https://000013.awsfcaj.com/><br><https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/business-continuity-plan-bcp.html> |
| 5 | - So sánh chuyển đổi dự phòng RDS Multi-AZ với khôi phục từ snapshot. | 17/12/2026 | 17/12/2026 | <https://000005.awsfcaj.com/> |
| 6 | - Ôn tập AWS Well-Architected <br> &emsp; + Bảo mật và độ tin cậy <br> &emsp; + Hiệu năng và chi phí | 18/12/2026 | 18/12/2026 | <https://cloudjourney.awsfcaj.com/><br><https://aws.amazon.com/architecture/well-architected/> |

### Kết quả đạt được tuần 12:

* Em biết cách xác định điểm khôi phục và thời hạn đưa dịch vụ hoạt động trở lại sau sự cố.
* **RPO (Recovery Point Objective)** – Mức mất dữ liệu tối đa có thể chấp nhận, tính theo thời gian. RPO giúp xác định tần suất sao lưu hoặc sao chép dữ liệu.
* **RTO (Recovery Time Objective)** – Thời gian tối đa cho phép từ lúc dịch vụ bị gián đoạn đến lúc hoạt động trở lại.
* **Kiểm thử phục hồi** – Khôi phục thử từ bản sao lưu, kiểm tra dữ liệu và đo thời gian thực hiện để đối chiếu với mục tiêu đã đặt.
* **Ví dụ – Sự cố lúc 10:00** <br> Với RPO 15 phút, điểm khôi phục phải từ 09:45 trở đi. Với RTO 1 giờ, dịch vụ phải hoạt động trở lại chậm nhất lúc 11:00.
