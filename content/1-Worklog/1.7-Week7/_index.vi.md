---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Chọn khóa chính cho bảng DynamoDB dựa trên cách ứng dụng truy vấn dữ liệu.
* Kết nối API Gateway với Lambda để đọc và ghi dữ liệu trong DynamoDB.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu mô hình dữ liệu NoSQL của DynamoDB gồm bảng, bản ghi và thuộc tính. | 09/11/2026 | 09/11/2026 | <https://000060.awsfcaj.com/> |
| 3 | - Phân biệt partition key, sort key và khóa chính ghép. | 10/11/2026 | 10/11/2026 | <https://000060.awsfcaj.com/> |
| 4 | - Đọc một bản ghi bằng GetItem. <br> - Truy vấn nhiều bản ghi bằng Query. | 11/11/2026 | 11/11/2026 | <https://000060.awsfcaj.com/><br><https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html> |
| 5 | - Dùng Lambda để đọc, thêm và xóa bản ghi trong DynamoDB. | 12/11/2026 | 12/11/2026 | <https://000133.awsfcaj.com/> |
| 6 | - Tạo REST API trên API Gateway và tích hợp các phương thức HTTP với Lambda. | 13/11/2026 | 13/11/2026 | <https://000135.awsfcaj.com/><br><https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html> |

### Kết quả đạt được tuần 7:

* Em biết cách chọn khóa để đọc một bản ghi hoặc truy vấn nhiều bản ghi liên quan qua API.
* **Khóa chính** – Một bảng có thể dùng riêng partition key hoặc kết hợp partition key với sort key. Trong trường hợp thứ hai, mỗi cặp giá trị xác định duy nhất một bản ghi.
* **Truy vấn dữ liệu** – GetItem đọc một bản ghi bằng đầy đủ khóa chính. Query yêu cầu một giá trị partition key và có thể thêm điều kiện cho sort key.
* **API Gateway và Lambda** – API Gateway chuyển yêu cầu đến hàm Lambda theo tuyến API. Hàm xử lý dữ liệu và gọi DynamoDB với quyền của execution role.
* **Ví dụ – Danh sách tài liệu** <br> Với tên thư mục làm partition key và tên tệp làm sort key, ứng dụng dùng Query để liệt kê tệp trong thư mục. Khi biết cả hai tên, ứng dụng dùng GetItem để lấy thông tin một tệp.

![Ứng dụng gửi yêu cầu qua API Gateway đến Lambda. Lambda đọc hoặc ghi dữ liệu trong DynamoDB.](../../../images/1-Worklog/api-lambda-dynamodb.png)
