---
title: "Week 14 Worklog"
date: 2026-12-28
weight: 14
chapter: false
pre: " <b> 1.14. </b> "
---

### Week 14 Objectives

Integrate sign-in into the web app and finish the Workshop demo.

### Weekly tasks

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | **Implement** sign-in with Amazon Cognito. | 12/28/2026 | 12/28/2026 | [app](https://github.com/magi-aws/app) |
| 3 | **Study** how the generation service sends requests to an Amazon SageMaker endpoint. | 12/29/2026 | 12/29/2026 | [multi-agent-system](https://github.com/magi-aws/multi-agent-system) |
| 4 | **Test** S3 code generation by switching the Region from Singapore to Tokyo. | 12/30/2026 | 12/30/2026 | [multi-agent-system](https://github.com/magi-aws/multi-agent-system) |
| 5 | **Run** the infrastructure pipeline on GitHub Actions and finish the Workshop section. | 12/31/2026 | 12/31/2026 | [infra](https://github.com/magi-aws/infra) |

### Week 14 Achievements

* **Sign-in** – The web app now has sign-up, sign-in and sign-out with Amazon Cognito.
* **Changing the Region** – Switching from Singapore to Tokyo only changed the Region in the code. Public access stayed blocked and versioning stayed on.
* **Infrastructure from a pipeline** – I ran a GitHub Actions workflow that created a server, a network and an S3 bucket on AWS, then removed them with the same workflow.
* **A complete demo** – From one sentence I got a diagram, Terraform and CloudFormation. The steps are in the [Workshop](../../5-workshop/).
