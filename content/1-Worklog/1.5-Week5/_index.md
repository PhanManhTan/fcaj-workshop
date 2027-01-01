---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Trace how an Application Load Balancer distributes requests across EC2 instances.
* Compare scheduled scaling with CPU-based target tracking.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Define the AMI, instance type and security group in an EC2 launch template. | 10/26/2026 | 10/26/2026 | <https://000006.awsfcaj.com/> |
| 3 | - Register EC2 instances in a target group. <br> - Review target health checks. | 10/27/2026 | 10/27/2026 | <https://000006.awsfcaj.com/> |
| 4 | - Configure an Application Load Balancer listener and HTTP routing rules. | 10/28/2026 | 10/28/2026 | <https://000006.awsfcaj.com/><br>[AWS diagram](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) |
| 5 | - Set the minimum, desired and maximum capacity of an Auto Scaling group. | 10/29/2026 | 10/29/2026 | <https://000006.awsfcaj.com/><br><https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html> |
| 6 | - Compare scheduled scaling with CPU-based target tracking. | 10/30/2026 | 10/30/2026 | <https://000006.awsfcaj.com/> |

### Week 5 Achievements:

* I can explain how the load balancer distributes requests and how Auto Scaling adjusts the number of instances.
* **Application Load Balancer** – Listener rules select a target group. The load balancer uses health checks to determine which targets are ready for traffic.
* **Auto Scaling group** – The group maintains its desired capacity within minimum and maximum limits. A schedule or a load metric such as average CPU utilization can change that capacity.
* **Example – Online registration** <br> A scheduled action can raise desired capacity from four to six instances before registration opens. The ALB starts routing requests to the new targets after they pass their initial health checks.

![An Application Load Balancer in two public subnets routes requests to an Auto Scaling group in two private subnets.](../../images/1-Worklog/auto-scaling.png)
