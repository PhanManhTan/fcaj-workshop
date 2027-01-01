---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Host a static website on Amazon S3.
* Connect an application on EC2 to a MySQL database on Amazon RDS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Create an S3 bucket and upload files. <br> - Identify each file’s object key. | 10/12/2026 | 10/12/2026 | <https://000057.awsfcaj.com/> |
| 3 | - Configure S3 static website hosting. <br> - Check the index document, read permissions and website endpoint. | 10/13/2026 | 10/13/2026 | <https://000057.awsfcaj.com/> |
| 4 | - Review RDS DB instances, database engines and DB subnet groups. | 10/14/2026 | 10/14/2026 | <https://000005.awsfcaj.com/> |
| 5 | - Create a MySQL DB instance on RDS. <br> - Choose the instance class, storage and security group. | 10/15/2026 | 10/15/2026 | <https://000005.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html> |
| 6 | - Connect from EC2 to the RDS endpoint on the MySQL port. <br> - Run a sample query. | 10/16/2026 | 10/16/2026 | <https://000005.awsfcaj.com/> |

### Week 3 Achievements:

* I can distinguish files suited to S3 from relational data that the application queries in RDS.
* **Amazon S3** – S3 stores files as objects in a bucket. An application retrieves an object using its key.
* **Amazon RDS** – An application connects using a database DNS name and port. A private database can restrict incoming connections to the application server’s security group.
* **Example – Online store** <br> S3 stores product images. The application on EC2 queries a MySQL database on RDS for prices and stock levels. The browser accesses the data through the application.

![An EC2 instance in a public subnet connects to RDS for MySQL in a private subnet within the same VPC.](../../images/1-Worklog/ec2-mysql.png)
