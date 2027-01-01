---
title: "Week 1 Worklog"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Explore the FCAJ curriculum and the main AWS service categories.
* Set up an AWS account, monitor spending and manage access with IAM.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 7 | - Attend the FCAJ Buildrathon 2026 kickoff with CMC Global. | 09/26/2026 | 09/26/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Review the FCAJ learning plan and program requirements. | 09/28/2026 | 09/28/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Explore AWS service categories <br> &emsp; + Compute and storage <br> &emsp; + Networking and databases | 09/29/2026 | 09/29/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Set up an AWS account. <br> - Explore the AWS Management Console and select a Region. | 09/30/2026 | 09/30/2026 | <https://000001.awsfcaj.com/> |
| 5 | - Create a monthly budget in AWS Budgets. <br> - Set an email alert threshold. | 10/01/2026 | 10/01/2026 | <https://000007.awsfcaj.com/> |
| 6 | - Explore AWS Identity and Access Management (IAM). <br> - Compare users, groups, roles and policies. | 10/02/2026 | 10/02/2026 | <https://000002.awsfcaj.com/><br><https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |

### Week 1 Achievements:

* I learned to set spending alerts and choose between an IAM group and a role when granting access.
* **AWS Budgets** – Alerts can track actual or forecast spending against a threshold. An email alert alone does not stop running resources.
* **IAM users and groups** – A user represents an identity in an AWS account. Policies attached to the group apply to all its members.
* **IAM role** – A role is an identity with its own permissions. A user or service that assumes it receives temporary credentials for the session.
* **IAM policy** – A policy specifies actions, resources and conditions. An explicit deny overrides an allow for the same request.
* **Example – Group-based access** <br> Testers need to see which EC2 instances are running. A group policy can grant them permission to list instances while reserving the ability to stop them for operations staff.

![An IAM user inherits group policies and can also have policies attached directly.](../../images/1-Worklog/iam-group-policy.png)
