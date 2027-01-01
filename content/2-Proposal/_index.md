---
title: "Proposal"
date: 2026-12-31
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Multi-Agent Generation of IaC for AWS (MAGI)

## From a plain-language request to verifiable Infrastructure as Code

### 1. Executive Summary

Our team proposes MAGI to help users describe AWS infrastructure in English or Vietnamese. AI agents clarify missing details, generate both Terraform and CloudFormation, and check the code against the original request before the user decides whether to deploy.

The initial catalog covers selected configurations for private S3 buckets, VPCs with IPv4 subnets and EC2 instances. The workshop uses Amazon S3 so participants can compare the request, code and check report locally.

### 2. Problem Statement

### What’s the Problem?

> “Create a private S3 bucket so I can recover overwritten files.”

The request describes a storage need but leaves out the AWS Region. A developer writing the code still needs to ask where to store the data, enable versioning and check public access. A configuration can pass a syntax check while missing one of these requirements.

### The Solution

MAGI asks for the Region and turns the confirmed requirements into checks. When the user chooses Singapore, reviewers can verify three decisions directly in the generated code.

| User requirement | Expected configuration |
| --- | --- |
| Store data in Singapore | The AWS provider uses `ap-southeast-1`. |
| Restrict public access | All four S3 Block Public Access settings are enabled. |
| Recover overwritten files | S3 Versioning has the status `Enabled`. |

### Benefits and Return on Investment

The team can reuse the same checks whenever the configuration changes. To measure the benefit, we plan to compare the time needed to write and review the same S3 configuration manually and with MAGI. We do not yet have enough measurements to estimate a payback period.

### 3. Solution Architecture

### AWS Services Used

An Application Load Balancer receives web traffic and forwards it to two Amazon EC2 instances in different Availability Zones. Amazon ECS runs the same four containers on each instance: the frontend, the backend, the engine and Terraform MCP. An Auto Scaling group replaces a failed instance and adds more when traffic grows. The engine also looks up AWS documentation through the public AWS Knowledge MCP. Amazon RDS for PostgreSQL stores conversations and run records in private subnets, with a standby in the second zone. Amazon S3 stores the generated code. Amazon Cognito handles sign-in, Amazon ECR stores the container images, AWS Secrets Manager keeps the database password, and Amazon CloudWatch collects logs. The LLM has its own pipeline in N. Virginia: Amazon SageMaker trains the model and hosts it for the app, with the model files in Amazon S3.

![System architecture: web app in Singapore and LLM pipeline in N. Virginia](/fcaj-workshop/images/2-Proposal/system-architecture.png)

### Why Fine-tune the LLM

The LLM has one specific task: read a request in plain language and turn it into a design in a fixed format. A general model knows many topics, but this task needs consistent answers.

* **Understand the request better.** In the team's test of 40 short requests, before any fine-tuning, Qwen3 14B understood 35 and the smaller 4B version understood 30. Fine-tuning on examples of this task aims to close that gap.
* **Lower the running cost.** If a small model does this task well, it needs less GPU memory and answers faster than a large one.
* **Keep the format stable.** The examples teach the model to return the fields the engine expects and to ask when details are missing.
* **Keep control of the model.** The model runs in the team's AWS account, so requests are not sent to a public LLM service.

Fine-tuning does not replace the checks. Templates still generate the code, and rules still review it. The team will use the fine-tuned model only if it beats the original on requests that were not in the training data.

### Component Design

| Component | Responsibility |
| --- | --- |
| [Web application](https://github.com/magi-aws/app) | A React and TypeScript interface collects the request. The FastAPI backend manages conversations and contacts the generation service. |
| [Multi-agent system](https://github.com/magi-aws/multi-agent-system) | The Planner defines the design. The Writer supplies the parameters that become Terraform and CloudFormation. The Reviewer checks the code and routes errors back for correction. A drawing tool reads the reviewed configuration. |
| [Platform infrastructure](https://github.com/magi-aws/infra) | CloudFormation templates describe Amazon Cognito for sign-in, the containers for the app, Amazon RDS for data and SageMaker for the model. |

Users receive Terraform and CloudFormation for the resources they asked for. The CloudFormation templates in the infrastructure repository are separate: they run the service itself.

### 4. Technical Implementation

1. The **Planner** asks for a missing Region and saves the confirmed requirements in `requirements.json`.
2. The **Writer** supplies the parameters needed to generate the resource blocks in `main.tf`.
3. The **Reviewer** compares the code against the requirements and writes `check-report.json`. It can send issues back to the Planner or Writer for up to two rounds of corrections.
4. **Draw** reads the reviewed configuration and produces `architecture.drawio`.

The infrastructure is written in CloudFormation and deployed with GitHub Actions. The app runs in Docker containers on Amazon ECS.

### 5. Timeline & Milestones

* **[Week 13](../1-worklog/1.13-week13/) (21–25 December)** – Ask for missing Regions, generate S3 Versioning settings and test whether the Reviewer catches missing versioning.
* **[Week 14](../1-worklog/1.14-week14/) (28–31 December)** – Integrate Cognito sign-in, switch the Region from Singapore to Tokyo and finish the workshop demo.

### 6. Budget Estimation

### Infrastructure Costs

The two parts are estimated separately. The web app has a monthly bill, which includes the LLM that answers its users. The LLM pipeline only costs money when the team trains the model.

**Web app, paid every month: Singapore (`ap-southeast-1`)**

| Service | Monthly use | USD/month |
| --- | --- | ---: |
| Amazon EC2 | Two `t3.small` instances with 30 GB disks, 730 hours | 44.30 |
| SageMaker Inference | The LLM on one `ml.g5.xlarge` in N. Virginia, 10 hours | 14.08 |
| Amazon RDS for PostgreSQL | One `db.t4g.micro` with a standby, 20 GB | 42.75 |
| Application Load Balancer | One load balancer, light traffic | 18.46 |
| Public IPv4 | Four addresses, 730 hours | 14.60 |
| AWS Secrets Manager | One secret | 0.40 |
| Amazon ECR | 2 GB of images | 0.20 |
| Amazon S3 | 1 GB of generated code | 0.03 |
| Amazon Cognito | 100 users, free under 10,000 | 0.00 |
| Amazon CloudWatch | Free under 5 GB of logs | 0.00 |
| **Web app total per month** | | **134.82** |

The LLM row assumes the GPU runs for 10 hours a month and stops when nobody uses it. Running it all month would cost about USD 1,028.

[Web app estimate on the AWS Pricing Calculator](https://calculator.aws/#/estimate?id=39c2fbd576f6947699cbd16aab034a20558ff358)

![Web app estimate on the AWS Pricing Calculator](/fcaj-workshop/images/2-Proposal/pricing-web-app.png)

**LLM pipeline, paid only when used: N. Virginia (`us-east-1`)**

| Service | Use per training run | USD/run |
| --- | --- | ---: |
| SageMaker Training | One `ml.g5.xlarge`, 4 hours | 5.77 |
| Amazon S3 | 10 GB of model files, kept for one month | 0.23 |
| **LLM pipeline total per run** | | **6.00** |

[LLM pipeline estimate on the AWS Pricing Calculator](https://calculator.aws/#/estimate?id=b66c64eefce7da4138fd2250677a45bea5c134ea)

![LLM pipeline estimate on the AWS Pricing Calculator](/fcaj-workshop/images/2-Proposal/pricing-llm-pipeline.png)

The calculator labels every total as monthly. For the LLM pipeline, that number is the cost of one training run.

### 7. Risk Assessment

#### Risk Matrix

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Missing Region | The generated configuration targets the wrong location. | Pause at `WAITING_FOR_INPUT` and ask the user. |
| Someone reads `SKIPPED` as `PASS` | A required check could be missed before deployment. | List skipped checks in the report and run them before applying changes. |
| The GPU endpoint stays up between demos | Spending could exceed the estimate. | Limit running hours and review resources after each session. |

#### Mitigation Strategies

The [SageMaker CloudFormation template](https://github.com/magi-aws/infra/blob/f85037a41a3a4f1ca715bc8aa813975b23757fbe/aws/inference.yml) currently keeps at least one instance running. The team plans to let the endpoint [scale to zero](https://docs.aws.amazon.com/sagemaker/latest/dg/endpoint-auto-scaling-zero-instances.html) when nobody uses it. The first request after that must wait for the GPU to start. Until this is in place, the team deletes the demo endpoint after each session.

If one instance fails, the load balancer sends traffic to the other while the Auto Scaling group starts a replacement. If the main database fails, Amazon RDS switches to the standby. RDS also backs up the database automatically. Extra instances added at busy times will raise the bill. The totals exclude taxes and resources that users provision separately.

#### Contingency Plans

If the endpoint is unavailable, the team can use `fixture` mode to demonstrate the workflow. If the code fails a check, the operator can review the report to trace the issue. Deployment stays disabled by default, and an operator must review and approve the plan before applying changes.

### 8. Expected Outcomes

#### Technical Improvements

The initial S3 request should trigger a question about the Region. Once the user selects Singapore, the system should return Terraform, CloudFormation, the confirmed requirements, a check report and a draw.io diagram. The user should be able to verify all three criteria in the table against the generated code.

#### Long-term Value

The sample requirements and report give the team repeatable checks for changes to the agents and a starting point for similar VPC and EC2 examples.

[Generate and review the code for S3 in the workshop](../5-workshop/)
