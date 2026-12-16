---
title: "Week 22 Worklog"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.22. </b> "
---

### Week 22 Objectives:

* **[Proposed — to confirm]** I wanted separate, verifiable flows for threshold alerts and for the scheduled spending summary.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Prepare cases below, at, and above the 80% and 100% budget thresholds. Record which notifications should appear at each threshold. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [SNS email subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) |
| Session 2 | **[Proposed — to confirm]** Add a transaction after a threshold has already been crossed. Define how to check the recorded alert flag and detect any duplicate email. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [DynamoDB condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Session 3 | **[Proposed — to confirm]** Draft a check from subscription confirmation to Lambda publish logs and email receipt. Record those outcomes separately. | To confirm | To confirm | Suggested sources — [SNS email subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Session 4 | **[Proposed — to confirm]** Review the Sunday 20:00 schedule in `Asia/Ho_Chi_Minh`. Compare the cron expression and timezone with the next expected invocation. | To confirm | To confirm | Suggested sources — [EventBridge Scheduler schedule types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · FinMate AI specification, v4 |
| Session 5 | **[Proposed — to confirm]** Prepare seven days of sample expense data and calculate the expected total. Compare the report text and email with the same figures. | To confirm | To confirm | Suggested sources — [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [SNS email subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) |

### Week 22 Achievements:

* **[Proposed — to confirm]** I can write cases for the 80% and 100% thresholds, including a follow-up expense to check whether a notification repeats.
* **[Proposed — to confirm]** I can trace a report from the scheduled invocation through its seven-day data and into the expected SNS email.
