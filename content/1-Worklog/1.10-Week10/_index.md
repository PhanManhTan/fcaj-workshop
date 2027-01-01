---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Use Session Manager to access EC2 and reach S3 from a private subnet.
* Distinguish network connectivity issues from S3 authorization errors.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Check the SSM Agent and IAM role for an EC2 Session Manager connection. | 11/30/2026 | 11/30/2026 | <https://000058.awsfcaj.com/> |
| 3 | - Review how EC2 uses an instance profile and IAM role to access S3. | 12/01/2026 | 12/01/2026 | <https://000048.awsfcaj.com/> |
| 4 | - Trace the route from a private subnet to S3 through a gateway endpoint. | 12/02/2026 | 12/02/2026 | <https://000111.awsfcaj.com/> |
| 5 | - Compare gateway and interface endpoints. <br> - Review the endpoint policy. | 12/03/2026 | 12/03/2026 | <https://000111.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html> |
| 6 | - Read VPC Flow Logs to identify IP addresses, ports and ACCEPT or REJECT decisions. | 12/04/2026 | 12/04/2026 | <https://000074.awsfcaj.com/> |

### Week 10 Achievements:

* I can distinguish a routing problem from a permissions issue when EC2 accesses S3.
* **S3 gateway endpoint** – AWS adds an S3 route to the selected route tables. Instances in the VPC can reach S3 in the same Region without a NAT gateway for that traffic.
* **Interface endpoint** – An interface endpoint uses private IP addresses in the selected subnets. With network connectivity and DNS configured, on-premises clients can also reach S3 through it.
* **VPC Flow Logs** – ACCEPT and REJECT describe how IP traffic was handled. S3 separately evaluates whether the request is authorized.
* **Example – Troubleshooting S3 access** <br> For a timeout, I check DNS, route tables and flow logs. For an S3 AccessDenied response, I check the role permissions, bucket policy and endpoint policy.

![Applications in the VPC use a gateway endpoint. On-premises clients reach an interface endpoint over VPN or Direct Connect.](../../images/1-Worklog/s3-private-access.png)
