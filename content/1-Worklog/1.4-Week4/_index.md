---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Use Lambda to start and stop EC2 instances by tag.
* Track resources, investigate errors and configure alarms in CloudWatch.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Select EC2 instances by tag for startup and shutdown with Lambda. | 10/19/2026 | 10/19/2026 | <https://000022.awsfcaj.com/> |
| 3 | - Choose a runtime and execution role. <br> - Test the Lambda function. | 10/20/2026 | 10/20/2026 | <https://000022.awsfcaj.com/> |
| 4 | - Compare CPU utilization across EC2 instances in CloudWatch. | 10/21/2026 | 10/21/2026 | <https://000008.awsfcaj.com/> |
| 5 | - Inspect log groups and log streams. <br> - Find errors with CloudWatch Logs Insights. | 10/22/2026 | 10/22/2026 | <https://000008.awsfcaj.com/> |
| 6 | - Set an alarm threshold for application errors and send notifications through SNS. | 10/23/2026 | 10/23/2026 | <https://000008.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html><br>[AWS diagram](https://aws.amazon.com/blogs/mt/detecting-remediating-process-issues-on-ec2-instances-using-amazon-cloudwatch-aws-systems-manager/) |

### Week 4 Achievements:

* I can trace application errors from log entries to a CloudWatch alarm and an SNS notification.
* **Lambda execution role** – Lambda assumes an IAM role when it runs a function. The start and stop functions need permission to perform those actions on the EC2 instances they manage.
* **CloudWatch metric filter** – A metric filter turns matching log events into a metric, such as an application error count.
* **CloudWatch alarm** – A metric alarm evaluates a threshold over a defined number of periods. Its configuration determines how many data points must breach the threshold.
* **Example – Application error alert** <br> If the application logs more than 3 errors per minute for 3 consecutive minutes, the alarm enters the ALARM state and CloudWatch notifies the SNS topic.

![CloudWatch sends an alarm through SNS to Lambda, which uses Systems Manager to restart a process on EC2.](../../images/1-Worklog/cloudwatch-alarm.png)

*In this example, the alarm treats missing process metrics as a breach. When the process stops reporting, SNS triggers a Lambda function to restart it through Systems Manager.*
