---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Mô tả tài nguyên và quan hệ phụ thuộc trong CloudFormation template.
* Theo dõi quá trình cập nhật stack và phát hiện thay đổi ngoài template.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách CloudFormation quản lý hạ tầng bằng template và stack. | 07/12/2026 | 07/12/2026 | <https://000037.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-overview.html> |
| 3 | - Đọc các phần Parameters, Resources và Outputs trong template. | 08/12/2026 | 08/12/2026 | <https://000037.awsfcaj.com/> |
| 4 | - Xác định thứ tự khởi tạo tài nguyên từ các quan hệ phụ thuộc. | 09/12/2026 | 09/12/2026 | <https://000037.awsfcaj.com/><br>[Sơ đồ AWS](https://docs.aws.amazon.com/whitepapers/latest/introduction-devops-aws/aws-cloudformation.html) |
| 5 | - Đọc stack events để tìm lỗi và theo dõi quá trình rollback. | 10/12/2026 | 10/12/2026 | <https://000037.awsfcaj.com/> |
| 6 | - Dùng drift detection để so sánh cấu hình thực tế với template. | 11/12/2026 | 11/12/2026 | <https://000037.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html> |

### Kết quả đạt được tuần 11:

* Em biết cách tìm nguyên nhân cập nhật stack thất bại và phát hiện cấu hình bị thay đổi thủ công.
* **Template và stack** – Template khai báo cấu hình mong muốn. CloudFormation xác định thứ tự tạo các tài nguyên phụ thuộc nhau và quản lý chúng trong cùng một stack.
* **Rollback** – Khi cập nhật thất bại, CloudFormation có thể đưa stack về trạng thái ổn định trước đó. Nhật ký sự kiện của stack giúp xác định tài nguyên gây lỗi.
* **Drift detection** – CloudFormation so sánh cấu hình thực tế với các thuộc tính được hỗ trợ và khai báo rõ trong template. Kết quả cho biết tài nguyên nào đã thay đổi.
* **Ví dụ – Thay đổi ngoài CloudFormation** <br> Template đặt thời gian ẩn thông điệp SQS là 30 giây. Sau khi giá trị này được đổi trực tiếp trên SQS thành 50 giây, kết quả kiểm tra ghi nhận hàng đợi ở trạng thái MODIFIED và stack ở trạng thái DRIFTED.

![Một template CloudFormation mô tả stack gồm bộ cân bằng tải, máy chủ web, máy chủ ứng dụng và cơ sở dữ liệu.](../../../images/1-Worklog/cloudformation.png)
