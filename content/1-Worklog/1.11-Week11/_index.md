---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Describe resources and their dependencies in a CloudFormation template.
* Monitor stack updates and detect configuration changes made outside CloudFormation.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore how CloudFormation manages infrastructure with templates and stacks. | 12/07/2026 | 12/07/2026 | <https://000037.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-overview.html> |
| 3 | - Review the Parameters, Resources and Outputs sections of a template. | 12/08/2026 | 12/08/2026 | <https://000037.awsfcaj.com/> |
| 4 | - Trace resource creation order from template dependencies. | 12/09/2026 | 12/09/2026 | <https://000037.awsfcaj.com/><br>[AWS diagram](https://docs.aws.amazon.com/whitepapers/latest/introduction-devops-aws/aws-cloudformation.html) |
| 5 | - Read stack events to find errors and follow a rollback. | 12/10/2026 | 12/10/2026 | <https://000037.awsfcaj.com/> |
| 6 | - Use drift detection to compare deployed settings with the template. | 12/11/2026 | 12/11/2026 | <https://000037.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html> |

### Week 11 Achievements:

* I can use stack events to investigate failed updates and detect manual configuration changes.
* **Templates and stacks** – A template declares the desired configuration. CloudFormation resolves resource dependencies and manages the resulting resources as a stack.
* **Rollback** – If an update fails, CloudFormation can restore the previous stable state. Stack events help identify the failed resource.
* **Drift detection** – CloudFormation compares actual configuration with supported properties explicitly set in the template. The results identify resources that have changed.
* **Example – A change outside CloudFormation** <br> The template sets an SQS visibility timeout of 30 seconds. After a direct change to 50 seconds in SQS, drift detection reports the queue as MODIFIED and the stack as DRIFTED.

![A CloudFormation template defines a stack that includes a load balancer, web and application servers, and databases.](../../images/1-Worklog/cloudformation.png)
