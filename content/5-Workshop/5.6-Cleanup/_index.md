---
title: "Delete the infrastructure"
date: 2026-12-21
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

I ran the workflows again with `destroy`, in reverse order. The order matters because CloudFormation refuses to delete a stack that another one still uses.

1. App - Containers
2. App - Servers
3. App - IAM roles
4. App - Sign-in
5. App - Load Balancer
6. App - Images
7. App - Database
8. App - Storage
9. App - Network
10. LLM - IAM role
11. LLM - Storage

![The destroy runs](../../images/5-Workshop/run/destroy-runs.png)

All 11 stacks reached `DELETE_COMPLETE`.

![CloudFormation after deletion](../../images/5-Workshop/run/stack-deleted.png)

[Back to the workshop contents](../)
