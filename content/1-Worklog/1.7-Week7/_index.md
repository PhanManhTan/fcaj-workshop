---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Choose DynamoDB keys based on the queries an application needs.
* Connect API Gateway to Lambda to read and write DynamoDB items.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore the DynamoDB data model, including tables, items and attributes. | 11/09/2026 | 11/09/2026 | <https://000060.awsfcaj.com/> |
| 3 | - Compare partition keys, sort keys and composite primary keys. | 11/10/2026 | 11/10/2026 | <https://000060.awsfcaj.com/> |
| 4 | - Retrieve one item with GetItem. <br> - Fetch related items with Query. | 11/11/2026 | 11/11/2026 | <https://000060.awsfcaj.com/><br><https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html> |
| 5 | - Use Lambda to read, add and delete items in DynamoDB. | 11/12/2026 | 11/12/2026 | <https://000133.awsfcaj.com/> |
| 6 | - Create a REST API in API Gateway and integrate HTTP methods with Lambda. | 11/13/2026 | 11/13/2026 | <https://000135.awsfcaj.com/><br><https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html> |

### Week 7 Achievements:

* I can choose keys for retrieving one item or querying related items through an API.
* **Primary key** – A table uses either a partition key alone or a partition key paired with a sort key. With a composite key, each pair uniquely identifies an item.
* **Data retrieval** – GetItem retrieves one item by its full primary key. Query requires a partition key value and can narrow results using a sort key condition.
* **API Gateway and Lambda** – API Gateway routes a request to Lambda. The function processes the data and calls DynamoDB using its execution role.
* **Example – Document list** <br> With the folder name as the partition key and the filename as the sort key, the application uses Query to list files in a folder. With both names, it uses GetItem to fetch a single file record.

![Clients call API Gateway, which invokes Lambda to read or write DynamoDB items.](../../images/1-Worklog/api-lambda-dynamodb.png)
