---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Package an application with Docker and store its image in Amazon ECR.
* Compare running ECS tasks on EC2 and Fargate.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Choose a base image and write a Dockerfile to package the application. | 11/23/2026 | 11/23/2026 | <https://000015.awsfcaj.com/> |
| 3 | - Run a container from a Docker image and map the application port. | 11/24/2026 | 11/24/2026 | <https://000015.awsfcaj.com/> |
| 4 | - Create an ECR repository. <br> - Tag and push the image. | 11/25/2026 | 11/25/2026 | <https://000016.awsfcaj.com/> |
| 5 | - Trace how an ECS cluster, task definition, task and service work together. | 11/26/2026 | 11/26/2026 | <https://000016.awsfcaj.com/><br><https://aws.amazon.com/blogs/containers/gradual-deployments-in-amazon-ecs-with-linear-and-canary-strategies/><br>[AWS diagram](https://aws.amazon.com/blogs/containers/a-deep-dive-into-resilience-and-availability-on-amazon-elastic-container-service/) |
| 6 | - Compare resource allocation and host management on EC2 and Fargate. | 11/27/2026 | 11/27/2026 | <https://000067.awsfcaj.com/> |

### Week 9 Achievements:

* I can trace a release from building the image to replacing running ECS tasks.
* **Amazon ECR** – ECR stores container images in repositories. A distinct tag for each release helps identify the image to deploy.
* **ECS tasks and services** – A task definition specifies images, resources and ports. A task is a running instance of that definition. An ECS service using replica scheduling maintains the desired task count.
* **EC2 and Fargate** – With EC2, the team manages the container hosts. With Fargate, AWS manages the hosts and the team specifies resources for each task.
* **Example – Rolling out a release** <br> The team pushes an image to ECR, registers a task definition revision and updates the ECS service. A rolling deployment gradually replaces the old tasks with new ones.

![Amazon ECS distributes three tasks across EC2 instances in three Availability Zones, with one task per zone.](../../images/1-Worklog/ecs-tasks.png)
