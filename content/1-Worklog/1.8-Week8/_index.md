---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Route events from one SNS topic to multiple SQS queues.
* Identify when a message can be delivered again and how to handle retries.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Identify the publisher and consumers of an order event. | 11/16/2026 | 11/16/2026 | <https://000077.awsfcaj.com/> |
| 3 | - Create an SNS topic and subscribe an email address. | 11/17/2026 | 11/17/2026 | <https://000077.awsfcaj.com/> |
| 4 | - Filter messages by attribute using subscription filter policies. | 11/18/2026 | 11/18/2026 | <https://000077.awsfcaj.com/><br><https://aws.amazon.com/blogs/compute/simplify-pubsub-messaging-with-amazon-sns-message-filtering/> |
| 5 | - Receive and delete SQS messages. <br> - Check the visibility timeout. | 11/19/2026 | 11/19/2026 | <https://000077.awsfcaj.com/><br><https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html> |
| 6 | - Connect multiple SQS queues to one SNS topic to route orders. | 11/20/2026 | 11/20/2026 | <https://000077.awsfcaj.com/><br>[AWS diagram](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-filtering.html) |

### Week 8 Achievements:

* I can route an event to multiple queues and identify when a consumer might receive a message again.
* **SNS fan-out** – A single publication to an SNS topic can deliver a copy to multiple SQS queues. Each consumer processes messages at its own pace.
* **Subscription filter policy** – A filter policy belongs to a subscription. SNS delivers a message to that subscription only when it matches the filter.
* **SQS visibility timeout** – SQS temporarily hides a message after delivery. If the consumer does not delete it before the timeout expires, the message can be delivered again.
* **Example – Routing orders** <br> In the lab, the barista queue receives every order. For orders of five or more drinks, SNS also sends a copy to the priority queue. The order ID helps a consumer recognize duplicate deliveries.

![An SNS FIFO topic filters price updates for two SQS FIFO queues and sends every update to an analytics queue.](../../images/1-Worklog/sns-filter-policies.png)
