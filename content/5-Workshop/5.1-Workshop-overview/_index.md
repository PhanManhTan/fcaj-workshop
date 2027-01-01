---
title: "System architecture"
date: 2026-12-21
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Infrastructure

The system has two parts. **App** is the web app, running on ECS and EC2. **LLM** is where the model is trained and stored.

![System architecture](../../images/2-Proposal/system-architecture.png)

## From one sentence to code

A request goes from the frontend through the backend to the [engine](https://github.com/magi-aws/multi-agent-system). From one design, the engine writes both Terraform (`main.tf`) and CloudFormation (`template.yaml`).

![Flowchart from the request to the result, through Planner, Writer, Reviewer and Draw. Diamonds are the conditions that decide the route. The Planner can look up AWS Knowledge MCP and Terraform MCP.](../../images/5-Workshop/agent-flowchart.png)

The blue agents normally use a language model. The Reviewer applies fixed rules.

| Stage | Task for the S3 request | Output |
| --- | --- | --- |
| Planner | Identify the privacy and recovery requirements and ask for the missing Region. | A follow-up question, then requirements and acceptance criteria in `requirements.json`. |
| Writer and renderer | Convert the design into parameters and render the AWS resource blocks. | `main.tf`, `template.yaml` |
| Reviewer | Compare Terraform with the criteria. | `check-report.json` |
| Draw | Build a diagram from the reviewed configuration. | `architecture.drawio` |

### What goes in and what comes out

![For each agent: the input, the steps and the output, with values from the S3 example.](../../images/5-Workshop/agent-input-output.png)

### When a check fails

I left out the Region. The workflow paused at `WAITING_FOR_INPUT`. If a configuration missed a requirement, the system could send it back to the Planner or Writer for up to two rounds of corrections.

I tested the correction loop with a first Writer response that deliberately left out versioning. The Reviewer caught the omission. The Writer added versioning in the second round.

![Round 1 fails because versioning is off. The failed checks go back to the Planner and Writer. Round 2 passes.](../../images/5-Workshop/correction-round.png)

[Next – The infrastructure pipeline](../5.2-pipeline/)
