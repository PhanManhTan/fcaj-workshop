---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Phân luồng sự kiện từ một SNS topic đến nhiều hàng đợi SQS.
* Tìm hiểu cách xử lý thông điệp được gửi lại khi hết thời gian chờ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xác định bên phát và bên nhận sự kiện đặt hàng. | 16/11/2026 | 16/11/2026 | <https://000077.awsfcaj.com/> |
| 3 | - Tạo SNS topic và đăng ký nhận thông báo qua email. | 17/11/2026 | 17/11/2026 | <https://000077.awsfcaj.com/> |
| 4 | - Lọc thông điệp theo thuộc tính bằng filter policy của từng subscription. | 18/11/2026 | 18/11/2026 | <https://000077.awsfcaj.com/><br><https://aws.amazon.com/blogs/compute/simplify-pubsub-messaging-with-amazon-sns-message-filtering/> |
| 5 | - Nhận và xóa thông điệp trong SQS. <br> - Kiểm tra visibility timeout. | 19/11/2026 | 19/11/2026 | <https://000077.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html> |
| 6 | - Kết nối SNS với nhiều hàng đợi SQS để phân luồng đơn hàng. | 20/11/2026 | 20/11/2026 | <https://000077.awsfcaj.com/><br>[Sơ đồ AWS](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-filtering.html) |

### Kết quả đạt được tuần 8:

* Em hiểu cách gửi một sự kiện đến nhiều hàng đợi và nhận biết khi nào ứng dụng có thể nhận lại thông điệp.
* **SNS fan-out** – Một lần phát lên SNS topic có thể chuyển cùng một sự kiện đến nhiều hàng đợi SQS. Mỗi ứng dụng có thể xử lý hàng đợi của mình theo tốc độ riêng.
* **Subscription filter policy** – Bộ lọc gắn với từng đăng ký nhận tin. SNS chỉ chuyển thông điệp khớp với điều kiện của đăng ký đó.
* **SQS visibility timeout** – Khi ứng dụng nhận thông điệp, SQS tạm ẩn thông điệp đó. Nếu ứng dụng chưa xóa trước khi hết hạn, thông điệp có thể được nhận lại.
* **Ví dụ – Phân luồng đơn hàng** <br> Trong bài lab, hàng đợi pha chế nhận mọi đơn. Với đơn từ 5 ly trở lên, SNS gửi thêm một bản sao đến hàng đợi ưu tiên. Nếu ứng dụng phải xử lý lại thông điệp, mã đơn hàng giúp nhận ra đơn trùng.

![SNS lọc các bản tin cập nhật giá cho hai hàng đợi SQS FIFO và gửi toàn bộ bản tin đến hàng đợi phân tích.](../../../images/1-Worklog/sns-filter-policies.png)
