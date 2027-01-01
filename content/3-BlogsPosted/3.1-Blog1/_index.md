---
title: "AWS Emulator: Test AWS applications on your own machine"
menuTitle: "Blog 1 – AWS Emulator"
date: 2026-11-13
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

[Read the original post in the AWS Study Group on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2336299400468352)

When I ask a coding agent to save data to DynamoDB, I want to know whether the application can read back exactly what it wrote. With **AWS Emulator**, the agent can create a local table, write an item, and compare the result of a read with the original item. If the two differ, the agent can use that output to fix the code and run the test again.

On November 11, 2026, [AWS introduced AWS Emulator](https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/), a tool that emulates AWS APIs on a developer’s machine or in a CI pipeline. Once I point the AWS CLI or SDK at the local endpoint, the emulator handles the requests. These tests don’t require an AWS account.

I also use the emulator to practice CLI commands and try SDK calls. In this demo, I run the emulator in Docker, use the AWS CLI to work with S3, DynamoDB, and SQS, and check DynamoDB writes with Boto3.

## 1. Run AWS Emulator in Docker

I use Bash on Linux or WSL, Docker, AWS CLI v2, and Python 3 with the `venv` module. In an empty directory, create a `Dockerfile` using the [AWS instructions](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html). Run the commands below in the same terminal.

```bash
docker build -t aws-emulator .
mkdir -p "$HOME/.aws/emulator"
docker run -d --rm --name aws-emulator-demo \
  --user "$(id -u):$(id -g)" --memory=2g --memory-swap=2g \
  -p 127.0.0.1:9297:9297 -e HOME="$HOME" -e EMULATOR_TELEMETRY=off \
  -v "$HOME/.aws/emulator:$HOME/.aws/emulator" aws-emulator -p 9297
docker ps --filter name=aws-emulator-demo
```

Docker publishes port `9297` only on `127.0.0.1`. The shared directory `~/.aws/emulator` lets the CLI and Boto3 read the configuration, certificate, and credentials the emulator generates.

![Docker builds the aws-emulator image and lists the aws-emulator-demo container running on port 9297.](../../images/3-Blogs/Screenshot%202026-11-13%20164434.png)

## 2. Check where the AWS CLI sends requests

In the screenshot, I use `source scripts/env.sh`. You can set the variables directly in a dedicated Bash session to leave your usual AWS configuration intact.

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

**Continue only if STS returns account `000000000000` and the ARN `arn:aws:iam::000000000000:user/emulator`.** If either value differs, check the endpoint and environment variables before creating any resources.

![The AWS CLI uses https://127.0.0.1:9297 and STS identifies the caller as user/emulator.](../../images/3-Blogs/Screenshot%202026-11-13%20164657.png)

## 3. Upload a file to Amazon S3 and read it back

I create `demo-bucket`, upload `hello.txt`, and download it as `downloaded.txt` to check its contents.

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

The object listing shows that `hello.txt` is 10 bytes long, including the newline. The `cat` command prints `Hello S3!`. After I delete the file, `aws s3 ls` returns an empty listing.

![The S3 listing shows a 10-byte file, followed by the downloaded text and confirmation that the object was deleted.](../../images/3-Blogs/Screenshot%202026-11-13%20164955.png)

## 4. Write and read DynamoDB items with Boto3

I create `demo-table` with a string partition key named `id`, wait for the table to become available, and install Boto3 in a Python virtual environment.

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

Save the following code as `dynamodb_read_write.py`. This shorter version reads the item by its newly generated `id`. The assertion fails if the item is missing or any field differs from what the script wrote.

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

Run the following pair of commands twice. Each run of the Python script creates a new `id`. I use `scan` to inspect the contents of this small test table.

```bash
python dynamodb_read_write.py
aws dynamodb scan --table-name demo-table \
  --query 'Items[].{ID:id.S,Message:message.S,CreatedAt:created_at.S}' \
  --output table
```

![After two Python runs, the scan shows two items with the same Hello from Python! message and different IDs and timestamps.](../../images/3-Blogs/Screenshot%202026-11-13%20182238.png)

To check a single item with the CLI, paste an `id` from the scan at the `ID` prompt. The `get-item` command should return that ID and the message `Hello from Python!`.

```bash
read -r -p "ID: " ITEM_ID
aws dynamodb get-item --table-name demo-table \
  --key "id={S=$ITEM_ID}" --consistent-read \
  --query 'Item.{ID:id.S,Message:message.S}' --output table
```

![The get-item command looks up a specific ID in demo-table and returns the message written by Python.](../../images/3-Blogs/Screenshot%202026-11-13%20172459.png)

## 5. Send and receive a message with Amazon SQS

I save the URL of `demo-queue` in `QUEUE_URL`, send a message, and wait up to five seconds to receive one message.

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

In the screenshot, the body reads `Hello SQS!` and the `MessageId` matches the one returned when I sent it. Receiving the message hides it for 300 seconds. Unless I delete it, it can become visible again after that interval.

![SQS returns the same MessageId when sending and receiving Hello SQS! on demo-queue.](../../images/3-Blogs/Screenshot%202026-11-13%20182347.png)

## 6. Stop the emulator

```bash
docker stop aws-emulator-demo
```

The emulator keeps its resources in memory, so stopping the container removes the test bucket, table, and queue. I close the Bash session to keep the demo settings out of my next session.

The DynamoDB example gives the coding agent a concrete test to run. Every field it reads back must match the item it sent. Before deployment, I still test on AWS to verify IAM permissions and how the services work together.

## References

- [AWS launch announcement](https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/)
- [AWS Emulator use cases](https://aws.amazon.com/products/developer-tools/emulator/)
- [DevelopersIO – Testing AWS Emulator with a coding agent](https://dev.classmethod.jp/en/articles/20261112-aws-emulator/)
- [AWS Emulator source code on GitHub](https://github.com/aws/aws-emulator)

![The aws/aws-emulator repository on GitHub and the introduction in its README.](../../images/3-Blogs/Screenshot%202026-11-13%20185500.png)

[#AWS](https://www.facebook.com/hashtag/aws) [#AWSEmulator](https://www.facebook.com/hashtag/awsemulator) [#Docker](https://www.facebook.com/hashtag/docker) [#CloudComputing](https://www.facebook.com/hashtag/cloudcomputing) [#CodingAgent](https://www.facebook.com/hashtag/codingagent)
