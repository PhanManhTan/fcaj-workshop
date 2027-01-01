---
title: "AWS Emulator: Giải pháp giả lập giúp kiểm thử ứng dụng sử dụng dịch vụ AWS ngay trên môi trường local"
menuTitle: "Blog 1 – AWS Emulator"
date: 2026-11-13
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

[Xem bài đăng gốc trong nhóm AWS Study Group trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2336299400468352)

Ngày 11/11/2026, [AWS giới thiệu AWS Emulator](https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/), công cụ mô phỏng các API của AWS, giúp lập trình viên và coding agent thử nghiệm ứng dụng trên máy cá nhân hoặc trong pipeline CI.

Để bắt đầu, mình khởi động emulator bằng Docker rồi cấu hình AWS CLI hoặc SDK trỏ đến endpoint local. Khi mình lưu tệp vào S3, đọc ghi dữ liệu trong DynamoDB hay gửi tin nhắn qua SQS, emulator xử lý các yêu cầu ngay trên máy. Phần thử nghiệm này không cần tài khoản AWS.

Mình thấy công cụ này hữu ích trong hai trường hợp.

- Học và thử các lệnh AWS CLI hoặc cách gọi API bằng SDK.
- Cho coding agent một môi trường để chạy code, kiểm tra kết quả và sửa lỗi trước khi triển khai lên AWS.

Ví dụ, khi nhờ agent viết chức năng lưu dữ liệu vào DynamoDB, mình có thể cho agent tạo bảng trên emulator, ghi dữ liệu rồi đọc lại để so sánh với bản ghi ban đầu. Nếu hai kết quả khác nhau, agent có thể dựa vào dữ liệu trả về để sửa code và chạy lại. Vòng lặp này giúp phát hiện sớm lỗi gọi API và lỗi xử lý dữ liệu.

Trong demo dưới đây, mình dùng AWS CLI để thao tác với S3, DynamoDB và SQS, kèm một ví dụ Python ngắn dùng Boto3 để kiểm tra dữ liệu trong DynamoDB.

## 1. Chạy AWS Emulator bằng Docker

Mình dùng Bash trên Linux hoặc WSL, Docker, AWS CLI v2 và Python 3 có sẵn mô-đun `venv`. Trong một thư mục trống, tạo tệp `Dockerfile` theo [hướng dẫn của AWS](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html) rồi chạy các lệnh sau trong cùng một cửa sổ terminal.

```bash
docker build -t aws-emulator .
mkdir -p "$HOME/.aws/emulator"
docker run -d --rm --name aws-emulator-demo \
  --user "$(id -u):$(id -g)" --memory=2g --memory-swap=2g \
  -p 127.0.0.1:9297:9297 -e HOME="$HOME" -e EMULATOR_TELEMETRY=off \
  -v "$HOME/.aws/emulator:$HOME/.aws/emulator" aws-emulator -p 9297
docker ps --filter name=aws-emulator-demo
```

Docker chỉ mở cổng `9297` trên `127.0.0.1`. Thư mục dùng chung `~/.aws/emulator` cho phép AWS CLI và Boto3 đọc cấu hình, chứng chỉ và thông tin xác thực do emulator tạo.

![Docker build image aws-emulator và hiển thị container aws-emulator-demo đang chạy trên cổng 9297.](../../../images/3-Blogs/Screenshot%202026-11-13%20164434.png)

## 2. Kiểm tra AWS CLI đang kết nối đến đâu

Trong ảnh mình dùng `source scripts/env.sh`. Bạn có thể thiết lập trực tiếp các biến dưới đây trong một phiên Bash riêng để giữ nguyên cấu hình AWS thường dùng.

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE AWS_DEFAULT_PROFILE
EMU_DIR="$HOME/.aws/emulator/9297"
export AWS_CONFIG_FILE="$EMU_DIR/config"
export AWS_SHARED_CREDENTIALS_FILE="$EMU_DIR/emulator_credentials"
export AWS_CA_BUNDLE="$EMU_DIR/ca.pem"
export AWS_ENDPOINT_URL=https://127.0.0.1:9297
export AWS_REGION=us-east-1 AWS_DEFAULT_REGION=us-east-1
export AWS_EC2_METADATA_DISABLED=true AWS_DISABLE_HOST_PREFIX_INJECTION=true
export AWS_PAGER=""

aws sts get-caller-identity --output table
```

**Chỉ tiếp tục khi STS trả về mã tài khoản `000000000000` và ARN `arn:aws:iam::000000000000:user/emulator`.** Nếu kết quả khác, hãy kiểm tra lại endpoint và các biến môi trường trước khi tạo tài nguyên.

![AWS CLI sử dụng endpoint https://127.0.0.1:9297 và STS trả về danh tính user/emulator.](../../../images/3-Blogs/Screenshot%202026-11-13%20164657.png)

## 3. Tải tệp lên Amazon S3 và đọc lại

Mình tạo bucket `demo-bucket`, tải tệp `hello.txt` lên rồi tải về dưới tên `downloaded.txt` để kiểm tra nội dung.

```bash
aws s3 mb s3://demo-bucket
printf 'Hello S3!\n' > hello.txt
aws s3 cp hello.txt s3://demo-bucket/hello.txt
aws s3api list-objects-v2 --bucket demo-bucket \
  --query 'Contents[].{File:Key,Bytes:Size}' --output table
aws s3 cp s3://demo-bucket/hello.txt downloaded.txt
cat downloaded.txt
aws s3 rm s3://demo-bucket/hello.txt
aws s3 ls s3://demo-bucket/
```

Danh sách object cho thấy `hello.txt` có kích thước 10 byte, tính cả ký tự xuống dòng. Lệnh `cat` in ra `Hello S3!`. Sau khi xóa tệp, lệnh `aws s3 ls` không còn liệt kê object nào.

![Terminal hiển thị tệp hello.txt có kích thước 10 byte, nội dung tải về và kết quả xóa tệp trên S3.](../../../images/3-Blogs/Screenshot%202026-11-13%20164955.png)

## 4. Ghi và đọc dữ liệu DynamoDB bằng Boto3

Mình tạo bảng `demo-table` với khóa phân vùng `id` kiểu chuỗi, đợi bảng sẵn sàng rồi cài Boto3 trong môi trường Python riêng.

```bash
aws dynamodb create-table --table-name demo-table \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name demo-table
aws dynamodb list-tables --output table

python3 -m venv .venv
source .venv/bin/activate
python -m pip install boto3
```

Lưu đoạn mã sau vào `dynamodb_read_write.py`. Bản rút gọn này đọc theo đúng `id` vừa tạo. Nếu thiếu bản ghi hoặc một trường có giá trị khác với dữ liệu đã ghi, phép kiểm tra `assert` sẽ báo lỗi.

```python
from datetime import datetime, timezone
from uuid import uuid4

import boto3

db = boto3.resource("dynamodb", endpoint_url="https://127.0.0.1:9297")
table = db.Table("demo-table")
item = {
    "id": uuid4().hex,
    "message": "Hello from Python!",
    "created_at": datetime.now(timezone.utc).isoformat(),
}
table.put_item(Item=item)
print("WRITE:", item)

result = table.get_item(Key={"id": item["id"]}, ConsistentRead=True)
assert result.get("Item") == item, result
print("READ:", result["Item"])
```

Chạy hai lệnh dưới đây hai lần. Mỗi lần chạy Python sẽ tạo một `id` mới. Mình dùng `scan` để xem các bản ghi trong bảng thử nghiệm nhỏ này.

```bash
python dynamodb_read_write.py
aws dynamodb scan --table-name demo-table \
  --query 'Items[].{ID:id.S,Message:message.S,CreatedAt:created_at.S}' \
  --output table
```

![Sau hai lần chạy Python, lệnh scan hiển thị hai bản ghi có cùng thông điệp Hello from Python! nhưng khác id và thời điểm tạo.](../../../images/3-Blogs/Screenshot%202026-11-13%20182238.png)

Để kiểm tra riêng một bản ghi bằng CLI, dán một `id` từ kết quả `scan` khi terminal hỏi `ID`. Lệnh `get-item` sẽ trả về đúng mã đó cùng thông điệp `Hello from Python!`.

```bash
read -r -p "ID: " ITEM_ID
aws dynamodb get-item --table-name demo-table \
  --key "id={S=$ITEM_ID}" --consistent-read \
  --query 'Item.{ID:id.S,Message:message.S}' --output table
```

![Lệnh get-item truy vấn một id cụ thể trong demo-table và trả về thông điệp do Python ghi.](../../../images/3-Blogs/Screenshot%202026-11-13%20172459.png)

## 5. Gửi và nhận tin nhắn qua Amazon SQS

Mình lưu URL của hàng đợi `demo-queue` vào biến `QUEUE_URL`, gửi tin nhắn rồi nhận lại tối đa một tin trong vòng 5 giây.

```bash
QUEUE_URL=$(aws sqs create-queue --queue-name demo-queue \
  --query QueueUrl --output text)
aws sqs list-queues --output table
aws sqs send-message --queue-url "$QUEUE_URL" --message-body 'Hello SQS!' \
  --query '{MessageId:MessageId}' --output table
aws sqs receive-message --queue-url "$QUEUE_URL" \
  --max-number-of-messages 1 --wait-time-seconds 5 --visibility-timeout 300 \
  --query 'Messages[].{Body:Body,MessageId:MessageId,ReceiptHandle:ReceiptHandle}' \
  --output table
```

Trong ảnh, nội dung nhận được là `Hello SQS!` và `MessageId` trùng với mã trả về khi gửi. Nhận tin nhắn chỉ tạm ẩn nó trong 300 giây. Nếu không xóa, tin nhắn có thể xuất hiện lại sau khoảng thời gian này.

![SQS trả về cùng một MessageId khi gửi và nhận tin nhắn Hello SQS! trong demo-queue.](../../../images/3-Blogs/Screenshot%202026-11-13%20182347.png)

## 6. Dừng emulator

```bash
docker stop aws-emulator-demo
```

Emulator lưu tài nguyên trong bộ nhớ nên khi dừng container, bucket, bảng và hàng đợi thử nghiệm cũng biến mất. Mình đóng phiên Bash này để các biến môi trường của demo không ảnh hưởng đến lần làm việc tiếp theo.

Với ví dụ DynamoDB, mình có thể giao cho coding agent một tiêu chí kiểm thử cụ thể là bản ghi đọc lại phải khớp với bản ghi đã gửi. Trước khi triển khai, mình vẫn kiểm thử trên AWS để xác nhận quyền IAM và cách các dịch vụ phối hợp trong môi trường thực tế.

## Tài liệu tham khảo

- [Bài giới thiệu chính thức của AWS](https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/)
- [Các trường hợp sử dụng AWS Emulator](https://aws.amazon.com/products/developer-tools/emulator/)
- [DevelopersIO – Thử nghiệm AWS Emulator cùng coding agent](https://dev.classmethod.jp/en/articles/20261112-aws-emulator/)
- [Mã nguồn AWS Emulator trên GitHub](https://github.com/aws/aws-emulator)

![Kho mã nguồn aws/aws-emulator trên GitHub và phần giới thiệu trong README.](../../../images/3-Blogs/Screenshot%202026-11-13%20185500.png)

[#AWS](https://www.facebook.com/hashtag/aws) [#AWSEmulator](https://www.facebook.com/hashtag/awsemulator) [#Docker](https://www.facebook.com/hashtag/docker) [#CloudComputing](https://www.facebook.com/hashtag/cloudcomputing) [#CodingAgent](https://www.facebook.com/hashtag/codingagent)
