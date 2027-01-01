---
title: "Bản đề xuất"
date: 2026-12-31
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Multi-Agent Generation of IaC for AWS (MAGI)

## Từ yêu cầu bằng lời đến Infrastructure as Code có thể kiểm tra

### 1. Tóm tắt điều hành

Nhóm em đề xuất MAGI để hỗ trợ người dùng mô tả hạ tầng AWS bằng tiếng Việt hoặc tiếng Anh. Các AI agent phối hợp để hỏi lại khi thiếu thông tin, tạo cả Terraform lẫn CloudFormation và kiểm tra từng yêu cầu trước khi người dùng quyết định triển khai.

Phiên bản đầu hỗ trợ một số cấu hình cho S3 bucket riêng tư, VPC có subnet IPv4 và EC2. Workshop tập trung vào Amazon S3 để người học có thể đối chiếu yêu cầu với mã và báo cáo ngay trên máy.

### 2. Tuyên bố vấn đề

*Vấn đề hiện tại*

> “Tạo một bucket S3 riêng tư để có thể lấy lại tệp bị ghi đè.”

Yêu cầu này nêu rõ nhu cầu lưu trữ nhưng còn thiếu Region. Người viết code cần hỏi thêm nơi lưu dữ liệu, bật tính năng lưu phiên bản và kiểm tra quyền truy cập công khai. Nếu bỏ sót một bước, cấu hình có thể hợp lệ về cú pháp nhưng vẫn chưa đáp ứng nhu cầu của người dùng.

*Giải pháp*

MAGI hỏi người dùng về Region, sau đó chuyển yêu cầu đã xác nhận thành các tiêu chí kiểm tra. Với lựa chọn Singapore, nhóm có thể đối chiếu trực tiếp ba tiêu chí sau với code sinh ra.

| Nhu cầu | Cấu hình cần thấy |
| --- | --- |
| Lưu dữ liệu tại Singapore | AWS provider dùng `ap-southeast-1`. |
| Giới hạn truy cập công khai | Cả bốn tùy chọn S3 Block Public Access đều bật. |
| Lấy lại tệp bị ghi đè | S3 Versioning có trạng thái `Enabled`. |

*Lợi ích và hoàn vốn đầu tư (ROI)*

Nhóm có thể dùng lại bộ tiêu chí mỗi khi thay đổi cấu hình. Để đánh giá hiệu quả, nhóm sẽ so sánh thời gian tạo và review cùng một cấu hình S3 theo cách thủ công và với MAGI. Hiện chưa có đủ dữ liệu để ước tính thời gian hoàn vốn.

### 3. Kiến trúc giải pháp

*Dịch vụ AWS sử dụng*

Application Load Balancer nhận truy cập web rồi chuyển đến 2 máy Amazon EC2 đặt ở 2 Availability Zone. Trên mỗi máy, Amazon ECS chạy đủ 4 container: frontend, backend, engine và Terraform MCP. Auto Scaling group thay máy bị hỏng và thêm máy khi đông người dùng. Engine còn tra tài liệu AWS qua AWS Knowledge MCP, một dịch vụ công khai của AWS. Amazon RDS for PostgreSQL lưu hội thoại và thông tin từng lần chạy trong private subnet, có bản standby ở Availability Zone thứ hai. Amazon S3 lưu code đã sinh ra. Amazon Cognito xử lý đăng nhập, Amazon ECR lưu container image, AWS Secrets Manager giữ mật khẩu database và Amazon CloudWatch thu thập log. LLM có pipeline riêng ở N. Virginia: Amazon SageMaker train model và chạy model cho app, file của model lưu trên Amazon S3.

![Kiến trúc hệ thống: web app ở Singapore và LLM pipeline ở N. Virginia](/fcaj-workshop/images/2-Proposal/system-architecture.png)

*Vì sao fine-tune LLM*

LLM chỉ làm một việc cụ thể: đọc yêu cầu viết bằng lời thường rồi chuyển thành bản thiết kế theo định dạng cố định. Model phổ thông biết nhiều chủ đề, còn việc này cần câu trả lời ổn định.

* **Hiểu yêu cầu đúng hơn.** Nhóm thử 40 yêu cầu ngắn khi chưa fine-tune: Qwen3 14B hiểu đúng 35, bản nhỏ hơn 4B hiểu đúng 30. Fine-tune bằng ví dụ của đúng việc này nhằm rút ngắn khoảng cách đó.
* **Giảm chi phí vận hành.** Nếu model nhỏ làm tốt việc này, nhóm cần ít bộ nhớ GPU hơn và nhận câu trả lời nhanh hơn so với model lớn.
* **Giữ định dạng ổn định.** Các ví dụ dạy model trả về đúng những trường engine cần và biết hỏi lại khi thiếu thông tin.
* **Tự quản lý model.** Model chạy trong tài khoản AWS của nhóm, nên yêu cầu của người dùng không bị gửi sang dịch vụ LLM công cộng.

Fine-tune không thay thế bước kiểm tra. Code vẫn được sinh từ template và được kiểm tra bằng luật. Nhóm chỉ dùng model đã fine-tune nếu nó làm tốt hơn model gốc trên những yêu cầu không có trong dữ liệu train.

*Thiết kế thành phần*

| Thành phần | Vai trò |
| --- | --- |
| [Ứng dụng web](https://github.com/magi-aws/app) | Giao diện React và TypeScript nhận yêu cầu. Backend FastAPI quản lý hội thoại và chuyển yêu cầu đến dịch vụ sinh mã. |
| [Hệ thống đa tác tử](https://github.com/magi-aws/multi-agent-system) | Planner chốt thiết kế. Writer cung cấp tham số để sinh Terraform và CloudFormation. Reviewer kiểm tra mã và chuyển lỗi về bước cần sửa. Công cụ vẽ sơ đồ đọc cấu hình đã duyệt. |
| [Hạ tầng vận hành](https://github.com/magi-aws/infra) | Các template CloudFormation mô tả Amazon Cognito cho đăng nhập, các container cho ứng dụng, Amazon RDS cho dữ liệu và SageMaker cho model. |

Người dùng nhận cả Terraform và CloudFormation cho hạ tầng họ yêu cầu. Các template CloudFormation trong repo hạ tầng là phần riêng, dùng để chạy chính hệ thống này.

### 4. Triển khai kỹ thuật

*Các giai đoạn triển khai*

1. **Planner** hỏi người dùng nếu thiếu Region và lưu yêu cầu đã xác nhận vào `requirements.json`.
2. **Writer** chuyển thiết kế thành tham số để tạo các khối tài nguyên trong `main.tf`.
3. **Reviewer** đối chiếu mã với yêu cầu và ghi kết quả vào `check-report.json`. Nếu phát hiện sai lệch, hệ thống có thể chuyển về Planner hoặc Writer để sửa tối đa hai lượt.
4. **Draw** đọc cấu hình đã kiểm tra và tạo sơ đồ `architecture.drawio`.

*Yêu cầu kỹ thuật*

Hạ tầng viết bằng CloudFormation và triển khai qua GitHub Actions. Ứng dụng chạy trong các container Docker trên Amazon ECS.

### 5. Lộ trình & Mốc triển khai

* **[Tuần 13](../1-worklog/1.13-week13/) (21–25/12)** – Xây dựng luồng hỏi Region, tạo cấu hình S3 Versioning và kiểm tra trường hợp thiếu Versioning.
* **[Tuần 14](../1-worklog/1.14-week14/) (28–31/12)** – Tích hợp đăng nhập bằng Cognito, thử đổi Region từ Singapore sang Tokyo và hoàn thành phần demo của Workshop.

### 6. Ước tính ngân sách

*Chi phí hạ tầng*

Hai phần được dự toán riêng. Web app trả tiền hằng tháng, gồm cả LLM trả lời người dùng. LLM pipeline chỉ tốn tiền khi nhóm train model.

**Web app, trả hằng tháng: Singapore (`ap-southeast-1`)**

| Dịch vụ | Mức dùng mỗi tháng | USD/tháng |
| --- | --- | ---: |
| Amazon EC2 | 2 máy `t3.small`, mỗi máy có ổ đĩa 30 GB, 730 giờ | 44,30 |
| SageMaker Inference | LLM chạy trên 1 máy `ml.g5.xlarge` ở N. Virginia, 10 giờ | 14,08 |
| Amazon RDS for PostgreSQL | 1 máy `db.t4g.micro` kèm bản standby, 20 GB | 42,75 |
| Application Load Balancer | 1 load balancer, ít truy cập | 18,46 |
| Public IPv4 | 4 địa chỉ, 730 giờ | 14,60 |
| AWS Secrets Manager | 1 secret | 0,40 |
| Amazon ECR | 2 GB image | 0,20 |
| Amazon S3 | 1 GB code đã sinh ra | 0,03 |
| Amazon Cognito | 100 người dùng, miễn phí dưới 10.000 | 0,00 |
| Amazon CloudWatch | Miễn phí dưới 5 GB log | 0,00 |
| **Tổng Web app mỗi tháng** | | **134,82** |

Dòng LLM giả định GPU chạy 10 giờ mỗi tháng và tự tắt khi không có người dùng. Nếu chạy cả tháng thì tốn khoảng 1.028 USD.

[Dự toán Web app trên AWS Pricing Calculator](https://calculator.aws/#/estimate?id=39c2fbd576f6947699cbd16aab034a20558ff358)

![Dự toán Web app trên AWS Pricing Calculator](/fcaj-workshop/images/2-Proposal/pricing-web-app.png)

**LLM pipeline, chỉ trả khi dùng: N. Virginia (`us-east-1`)**

| Dịch vụ | Mức dùng mỗi lần train | USD/lần |
| --- | --- | ---: |
| SageMaker Training | 1 máy `ml.g5.xlarge`, 4 giờ | 5,77 |
| Amazon S3 | 10 GB file của model, lưu 1 tháng | 0,23 |
| **Tổng LLM pipeline mỗi lần train** | | **6,00** |

[Dự toán LLM pipeline trên AWS Pricing Calculator](https://calculator.aws/#/estimate?id=b66c64eefce7da4138fd2250677a45bea5c134ea)

![Dự toán LLM pipeline trên AWS Pricing Calculator](/fcaj-workshop/images/2-Proposal/pricing-llm-pipeline.png)

AWS Pricing Calculator luôn ghi tổng là theo tháng. Với LLM pipeline, con số đó là chi phí của một lần train.

### 7. Đánh giá rủi ro

*Ma trận rủi ro*

| Rủi ro | Tác động | Biện pháp |
| --- | --- | --- |
| Yêu cầu thiếu Region | Tạo cấu hình sai nơi lưu dữ liệu | Dừng ở `WAITING_FOR_INPUT` và hỏi lại người dùng. |
| Người dùng hiểu nhầm `SKIPPED` là `PASS` | Bỏ sót bước kiểm tra trước khi triển khai | Liệt kê các bước chưa chạy trong báo cáo và kiểm tra lại trước khi áp dụng. |
| Endpoint GPU chạy ngoài giờ demo | Chi phí vượt dự toán | Giới hạn thời gian sử dụng và kiểm tra tài nguyên sau mỗi buổi. |

*Chiến lược giảm thiểu*

[Template CloudFormation cho SageMaker](https://github.com/magi-aws/infra/blob/f85037a41a3a4f1ca715bc8aa813975b23757fbe/aws/inference.yml) hiện luôn giữ tối thiểu một máy. Nhóm dự định cho endpoint [scale về 0](https://docs.aws.amazon.com/sagemaker/latest/dg/endpoint-auto-scaling-zero-instances.html) khi không có người dùng. Yêu cầu đầu tiên sau đó sẽ phải chờ GPU khởi động. Trong lúc chưa làm xong, nhóm xóa endpoint demo sau mỗi buổi.

Nếu một máy hỏng, load balancer chuyển truy cập sang máy còn lại trong lúc Auto Scaling group tạo máy mới. Nếu database chính hỏng, Amazon RDS chuyển sang bản standby. RDS cũng tự động backup database. Chi phí sẽ tăng khi Auto Scaling group thêm máy lúc đông người dùng. Các số trên chưa gồm thuế và tài nguyên do người dùng tự triển khai.

*Kế hoạch dự phòng*

Nếu endpoint chưa sẵn sàng, nhóm có thể dùng `fixture` để demo quy trình tạo mã. Nếu kết quả chưa đạt yêu cầu, người vận hành giữ lại báo cáo để tìm lỗi. Tính năng triển khai mặc định tắt và cần có người duyệt kế hoạch thay đổi trước khi áp dụng.

### 8. Kết quả kỳ vọng

*Cải tiến kỹ thuật*

Với yêu cầu S3 ban đầu, hệ thống phải hỏi Region. Khi người dùng chọn Singapore, kết quả phải có Terraform, CloudFormation, yêu cầu đã xác nhận, báo cáo kiểm tra và sơ đồ draw.io. Người đọc có thể đối chiếu cả ba tiêu chí trong bảng với mã sinh ra.

*Giá trị dài hạn*

Bộ yêu cầu và báo cáo mẫu giúp nhóm kiểm tra lại hành vi của hệ thống sau mỗi lần thay đổi agent, đồng thời cung cấp ví dụ để mở rộng sang VPC và EC2.

[Thực hành sinh và kiểm tra code cho S3](../5-workshop/)
