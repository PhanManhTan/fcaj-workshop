---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Plan backups and test data recovery.
* Review an AWS architecture against the application’s recovery point and recovery time objectives.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Create an AWS Backup plan. <br> - Choose a schedule and retention period. | 12/14/2026 | 12/14/2026 | <https://000013.awsfcaj.com/> |
| 3 | - Select a recovery point and verify the restored data. | 12/15/2026 | 12/15/2026 | <https://000013.awsfcaj.com/> |
| 4 | - Compare the recovery point objective (RPO) and recovery time objective (RTO). | 12/16/2026 | 12/16/2026 | <https://000013.awsfcaj.com/><br><https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/business-continuity-plan-bcp.html> |
| 5 | - Compare RDS Multi-AZ failover with restoring a snapshot. | 12/17/2026 | 12/17/2026 | <https://000005.awsfcaj.com/> |
| 6 | - Review AWS Well-Architected principles <br> &emsp; + Security and reliability <br> &emsp; + Performance and cost optimization | 12/18/2026 | 12/18/2026 | <https://cloudjourney.awsfcaj.com/><br><https://aws.amazon.com/architecture/well-architected/> |

### Week 12 Achievements:

* I can determine the required recovery point and the deadline for restoring service after an outage.
* **RPO (Recovery Point Objective)** – The maximum acceptable data loss, measured in time. RPO helps determine how frequently to back up or replicate data.
* **RTO (Recovery Time Objective)** – The maximum acceptable time between a service interruption and restoration of service.
* **Restore testing** – Restore a backup, validate the recovered data and measure the elapsed time against the recovery objectives.
* **Example – Outage at 10 am** <br> With a 15-minute RPO, the recovery point must be no earlier than 9:45 am. With a one-hour RTO, service must resume by 11 am.
