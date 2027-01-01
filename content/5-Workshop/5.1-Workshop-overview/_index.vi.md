---
title: "Kiến trúc hệ thống"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Hạ tầng

Hệ thống có hai phần. **App** là ứng dụng web chạy trên ECS và EC2. **LLM** là nơi huấn luyện và lưu mô hình.

![Kiến trúc hệ thống](../../../images/2-Proposal/system-architecture.png)

## Từ một câu đến code

Yêu cầu đi từ frontend qua backend đến [engine](https://github.com/magi-aws/multi-agent-system). Từ cùng một thiết kế, engine viết ra cả Terraform (`main.tf`) và CloudFormation (`template.yaml`).

![Lưu đồ từ câu yêu cầu đến kết quả, qua Planner, Writer, Reviewer và Draw. Hình thoi là điều kiện quyết định hướng đi. Planner có thể tra AWS Knowledge MCP và Terraform MCP.](../../../images/5-Workshop/agent-flowchart.png)

Các agent màu xanh thường dùng mô hình ngôn ngữ. Reviewer kiểm tra theo quy tắc cố định.

| Bước | Công việc với yêu cầu S3 | Kết quả |
| --- | --- | --- |
| Planner | Xác định bucket riêng tư, nhu cầu khôi phục và Region còn thiếu. | Câu hỏi bổ sung, sau đó là yêu cầu và tiêu chí kiểm tra trong `requirements.json`. |
| Writer và bộ sinh mã | Chuyển thiết kế thành tham số rồi dựng các khối tài nguyên AWS. | `main.tf`, `template.yaml` |
| Reviewer | Đối chiếu Terraform với từng tiêu chí. | `check-report.json` |
| Draw | Dựng sơ đồ từ cấu hình đã qua kiểm tra. | `architecture.drawio` |

### Đầu vào và đầu ra của từng agent

![Đầu vào, các bước xử lý và đầu ra của từng agent, dùng giá trị của ví dụ S3.](../../../images/5-Workshop/agent-input-output.png)

### Khi một kiểm tra không đạt

Em chưa nhập Region nên hệ thống dừng ở `WAITING_FOR_INPUT`. Khi cấu hình chưa đúng yêu cầu, hệ thống có thể chuyển lại cho Planner hoặc Writer sửa tối đa hai lượt.

Để thử cơ chế sửa lỗi, em cố tình cho Writer bỏ sót versioning ở lượt đầu. Reviewer phát hiện lỗi này. Sang lượt thứ hai, Writer đã bổ sung versioning.

![Lượt 1 không đạt vì versioning bị tắt. Các kiểm tra không đạt được gửi về Planner và Writer. Lượt 2 đạt.](../../../images/5-Workshop/correction-round.png)

[Tiếp theo – Pipeline tạo hạ tầng](../5.2-pipeline/)
