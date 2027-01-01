---
title: "Xóa hạ tầng"
date: 2026-12-21
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Em chạy lại các workflow với `destroy`, đi ngược thứ tự lúc tạo. Thứ tự này quan trọng vì CloudFormation không cho xóa một stack khi stack khác còn dùng nó.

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

![Các lượt destroy](../../../images/5-Workshop/run/destroy-runs.png)

Cả 11 stack đều ở trạng thái `DELETE_COMPLETE`.

![CloudFormation sau khi xóa](../../../images/5-Workshop/run/stack-deleted.png)

[Quay lại mục lục workshop](../)
