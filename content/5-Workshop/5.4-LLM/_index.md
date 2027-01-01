---
title: "LLM infrastructure"
date: 2026-12-21
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## 1. Storage

| Setting | Value |
| --- | --- |
| Training data bucket | Private, encrypted, versioned |
| Model files bucket | Private, encrypted, versioned |

[`stacks/llm/storage.yml`](https://github.com/magi-aws/infra/blob/main/stacks/llm/storage.yml)

![S3 buckets](../../images/5-Workshop/run/llm-s3.png)

## 2. IAM role

| Setting | Value |
| --- | --- |
| Used by | Amazon SageMaker |
| Permission | Read the model files bucket only |

[`stacks/llm/iam.yml`](https://github.com/magi-aws/infra/blob/main/stacks/llm/iam.yml)

![IAM role](../../images/5-Workshop/run/llm-role.png)

## 3. Model Registry, training and the LLM endpoint

The Model Registry code is ready in [`stacks/llm/registry.yml`](https://github.com/magi-aws/infra/blob/main/stacks/llm/registry.yml). My AWS account has no SageMaker quota yet for Model Registry or GPU servers, so I have not run these three parts.

[Next – The web app](../5.5-web-app/)
