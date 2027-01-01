---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Dùng Lambda để bật và tắt máy EC2 theo tag.
* Theo dõi tài nguyên, tìm lỗi và thiết lập cảnh báo với CloudWatch.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lọc máy EC2 theo tag để bật và tắt bằng Lambda. | 19/10/2026 | 19/10/2026 | <https://000022.awsfcaj.com/> |
| 3 | - Chọn runtime và execution role. <br> - Chạy thử hàm Lambda. | 20/10/2026 | 20/10/2026 | <https://000022.awsfcaj.com/> |
| 4 | - So sánh mức sử dụng CPU của các máy EC2 trên CloudWatch. | 21/10/2026 | 21/10/2026 | <https://000008.awsfcaj.com/> |
| 5 | - Xem log group và log stream. <br> - Tìm lỗi bằng CloudWatch Logs Insights. | 22/10/2026 | 22/10/2026 | <https://000008.awsfcaj.com/> |
| 6 | - Đặt ngưỡng cảnh báo theo số lỗi và gửi thông báo qua SNS. | 23/10/2026 | 23/10/2026 | <https://000008.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html><br>[Sơ đồ AWS](https://aws.amazon.com/blogs/mt/detecting-remediating-process-issues-on-ec2-instances-using-amazon-cloudwatch-aws-systems-manager/) |

### Kết quả đạt được tuần 4:

* Em biết cách theo dõi lỗi từ nhật ký ứng dụng đến khi CloudWatch gửi cảnh báo qua SNS.
* **Lambda execution role** – Lambda đảm nhận IAM role khi chạy hàm. Với bài lab bật và tắt máy EC2, role cần quyền thực hiện các thao tác tương ứng trên những máy được quản lý.
* **CloudWatch metric filter** – Bộ lọc chuyển các dòng nhật ký khớp mẫu thành dữ liệu đo lường, chẳng hạn số lỗi ứng dụng mỗi phút.
* **CloudWatch alarm** – Cảnh báo dựa trên ngưỡng, độ dài mỗi chu kỳ và số điểm dữ liệu vi phạm trong khoảng đánh giá.
* **Ví dụ – Cảnh báo lỗi ứng dụng** <br> Nếu ứng dụng ghi nhận hơn 3 lỗi mỗi phút trong 3 phút liên tiếp, cảnh báo chuyển sang trạng thái ALARM và CloudWatch gửi thông báo qua SNS.

![CloudWatch gửi cảnh báo qua SNS đến Lambda. Hàm Lambda dùng Systems Manager để khởi động lại tiến trình trên EC2.](../../../images/1-Worklog/cloudwatch-alarm.png)

*Trong sơ đồ này, CloudWatch được cấu hình để coi việc thiếu dữ liệu giám sát tiến trình là vi phạm ngưỡng. Khi mất dữ liệu, SNS kích hoạt hàm Lambda để khởi động lại tiến trình qua Systems Manager.*
