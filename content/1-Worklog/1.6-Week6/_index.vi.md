---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Phân phối nội dung từ S3 qua CloudFront và giới hạn quyền đọc tại nguồn.
* Xác định khi nào cần làm mới bộ nhớ đệm sau khi thay đổi tệp.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chuẩn bị tệp HTML, CSS và đường dẫn tài nguyên trên S3. | 02/11/2026 | 02/11/2026 | <https://000057.awsfcaj.com/> |
| 3 | - Tạo CloudFront distribution. <br> - Chọn S3 origin và trang mặc định. | 03/11/2026 | 03/11/2026 | <https://000094.awsfcaj.com/><br>[Sơ đồ AWS](https://aws.amazon.com/blogs/networking-and-content-delivery/host-single-page-applications-spa-with-tiered-ttls-on-cloudfront-and-s3/) |
| 4 | - Cấp quyền đọc S3 cho CloudFront bằng Origin Access Control và bucket policy. | 04/11/2026 | 04/11/2026 | <https://000094.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| 5 | - Kiểm tra ACL và cài đặt S3 Block Public Access. | 05/11/2026 | 05/11/2026 | <https://000069.awsfcaj.com/> |
| 6 | - Đối chiếu S3 Versioning với thời gian lưu đệm và invalidation trên CloudFront. | 06/11/2026 | 06/11/2026 | <https://000094.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html> |

### Kết quả đạt được tuần 6:

* Em biết cách giới hạn quyền đọc S3 cho CloudFront và làm mới từng tệp khi nội dung thay đổi.
* **CloudFront cache** – Khi có bản lưu còn hiệu lực, CloudFront trả nội dung từ điểm biên gần người dùng. Nếu chưa có bản lưu, CloudFront lấy nội dung từ nguồn.
* **Origin Access Control (OAC)** – CloudFront có thể ký yêu cầu gửi đến S3. Bucket policy cấp quyền cho distribution đọc đối tượng trong bucket riêng tư. S3 website endpoint không hỗ trợ OAC.
* **Versioning và invalidation** – S3 Versioning giữ các phiên bản tệp để phục hồi. CloudFront invalidation loại bản lưu theo đường dẫn khỏi bộ nhớ đệm trước khi hết hạn.
* **Ví dụ – Cập nhật logo** <br> Khi thay logo trên S3 nhưng giữ nguyên tên tệp, có thể yêu cầu CloudFront xóa bản lưu của riêng logo đó. Lần truy cập tiếp theo sẽ lấy ảnh mới từ nguồn.

![Trình duyệt và điểm biên CloudFront lưu vào bộ nhớ đệm các tệp lấy từ S3.](../../../images/1-Worklog/cloudfront-s3.png)
