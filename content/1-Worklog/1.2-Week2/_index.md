---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Design a VPC with public and private subnets.
* Launch an EC2 instance and check the rules required for SSH access.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Plan IPv4 CIDR blocks for public and private subnets in a VPC. | 10/05/2026 | 10/05/2026 | <https://000003.awsfcaj.com/> |
| 3 | - Check the route table and the default route to the internet gateway. | 10/06/2026 | 10/06/2026 | <https://000003.awsfcaj.com/> |
| 4 | - Choose EC2 settings <br> &emsp; + AMI and instance type <br> &emsp; + EBS volume | 10/07/2026 | 10/07/2026 | <https://000004.awsfcaj.com/> |
| 5 | - Launch a Linux EC2 instance. <br> - Select a subnet, public IP setting and security group. | 10/08/2026 | 10/08/2026 | <https://000004.awsfcaj.com/> |
| 6 | - Connect over SSH with a key pair. <br> - Check inbound and outbound rules for the security group and network ACL. | 10/09/2026 | 10/09/2026 | <https://000004.awsfcaj.com/><br><https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html> |

### Week 2 Achievements:

* I can trace an SSH connection through the route table, security group and network ACL.
* **Instance type** – The instance type determines the available vCPUs, memory and network performance.
* **Inbound and outbound** – Inbound rules identify permitted sources. Outbound rules identify permitted destinations. Both use destination ports for TCP and UDP.
* **Security group (stateful)** – A security group applies to the instance’s network interface and supports allow rules only. It automatically permits return traffic for an allowed connection.
* **Network ACL (stateless)** – A network ACL allows or denies traffic at the subnet boundary. It evaluates requests and responses independently.
* **Example – SSH access** <br> Suppose a client connects from ephemeral port 51000 to TCP port 22 on EC2. For this session, the security group needs only the inbound SSH rule. The subnet ACL must permit inbound TCP 22 and outbound TCP 51000 back to the client.

![Inbound traffic passes through the subnet network ACL before reaching the EC2 security group.](../../images/1-Worklog/security-group-network-acl.png)
