---
title: "Hạ tầng LLM"
date: 2026-12-21
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## 1. Storage

| Thành phần | Cấu hình |
| --- | --- |
| Bucket dữ liệu huấn luyện | Private, mã hóa, bật versioning |
| Bucket file mô hình | Private, mã hóa, bật versioning |

[`stacks/llm/storage.yml`](https://github.com/magi-aws/infra/blob/main/stacks/llm/storage.yml)

![S3 buckets](../../../images/5-Workshop/run/llm-s3.png)

## 2. IAM role

| Thành phần | Cấu hình |
| --- | --- |
| Dịch vụ dùng role | Amazon SageMaker |
| Quyền | Chỉ đọc bucket file mô hình |

[`stacks/llm/iam.yml`](https://github.com/magi-aws/infra/blob/main/stacks/llm/iam.yml)

![IAM role](../../../images/5-Workshop/run/llm-role.png)

## 3. Model Registry, huấn luyện và LLM endpoint

Code cho Model Registry đã có trong [`stacks/llm/registry.yml`](https://github.com/magi-aws/infra/blob/main/stacks/llm/registry.yml). Tài khoản AWS của em chưa được cấp hạn mức SageMaker cho Model Registry và máy GPU nên em chưa chạy ba phần này.

[Tiếp theo – Ứng dụng web](../5.5-web-app/)
