---
title: "The infrastructure pipeline"
date: 2026-12-21
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

The infrastructure is in [magi-aws/infra](https://github.com/magi-aws/infra). Each component has its own CloudFormation file and its own GitHub Actions workflow.

## 1. GitHub reaches AWS with an IAM role

GitHub Actions borrows an IAM role through OIDC, so no access key is stored. Only the `main` branch and the `production` environment of this repository can use the role.

![github-access-prod](../../images/5-Workshop/run/access-stack.png)

## 2. The workflows

| Workflow | Resources |
| --- | --- |
| App - Network | VPC, Security group |
| App - Storage | S3 bucket |
| App - Database | Amazon RDS, Secrets Manager |
| App - Images | Amazon ECR |
| App - Load Balancer | Load Balancer, Target group |
| App - Sign-in | Amazon Cognito |
| App - IAM roles | IAM roles |
| App - Servers | Amazon EC2, Auto Scaling group |
| App - Containers | Amazon ECS |
| LLM - Storage | S3 buckets |
| LLM - IAM role | IAM role |

The workflows are independent. When I change one component, I only run its own workflow again.

For each one I click **Run workflow**, choose `plan` to preview, then `apply` to create. Everything runs in the Sydney Region.

![The apply runs](../../images/5-Workshop/run/apply-runs.png)

Each run checks the template, lists the changes, creates the resources and prints the result.

![App - Network](../../images/5-Workshop/run/run-network.png)

## 3. The stacks on CloudFormation

![CloudFormation](../../images/5-Workshop/run/stacks.png)

[Next – App infrastructure](../5.3-app/)
