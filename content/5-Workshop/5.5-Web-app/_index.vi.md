---
title: "Ứng dụng web"
date: 2026-12-21
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Em mở ứng dụng web và nhập một câu.

**Create a private S3 bucket with versioning.**

![Câu yêu cầu tạo bucket trên ứng dụng web](../../../images/5-Workshop/run/app-ask.png)

Câu này chưa nói Region nên ứng dụng hỏi lại. Em chọn Singapore thì sơ đồ hiện ra. Khi em bấm vào đường nối, đường đó sáng lên và cho thấy chỉ người có quyền IAM mới vào được bucket.

![Sơ đồ với đường nối đang được chọn](../../../images/5-Workshop/run/app-diagram.png)

Trong tab **Source code**, định dạng mặc định là Terraform.

![Code Terraform trên ứng dụng web](../../../images/5-Workshop/run/app-terraform.png)

Em đổi định dạng sang **CloudFormation** và nhận được template cho cùng bucket đó.

![Template CloudFormation trên ứng dụng web](../../../images/5-Workshop/run/app-cloudformation.png)

[Tiếp theo – Xóa hạ tầng](../5.6-cleanup/)
