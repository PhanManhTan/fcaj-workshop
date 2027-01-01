---
title: "The web app"
date: 2026-12-21
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

I opened the web app and typed one sentence.

**Create a private S3 bucket with versioning.**

![My S3 request in the web app](../../images/5-Workshop/run/app-ask.png)

The sentence did not name a Region, so the app asked for it. I chose Singapore and it drew the diagram. Clicking the line highlights who reaches the bucket: only people with IAM access.

![Diagram with the selected line highlighted](../../images/5-Workshop/run/app-diagram.png)

In **Source code**, the format was Terraform by default.

![Terraform code in the web app](../../images/5-Workshop/run/app-terraform.png)

I switched the format to **CloudFormation** and got the template for the same bucket.

![CloudFormation template in the web app](../../images/5-Workshop/run/app-cloudformation.png)

[Next – Delete the infrastructure](../5.6-cleanup/)
