---
title: "Week 22 Worklog"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.22. </b> "
---

### Week 22 Objectives:

* Distinguish in-app notifications from email.
* Select eligible profiles for daily reminders and weekly reports.
* Examine duplicate delivery and concurrent updates.

### Tasks to be carried out this week:

**[Proposed — to confirm]** The dates assigned to individual tasks need confirmation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Review how to mark notifications as read in DynamoDB. Trace the 80% and 100% flags as spending falls and rises again. | 23/11/2026 | 23/11/2026 | [DynamoDB – Update expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Tuesday | Match MessageAttributes.userId to the SNS subscription filter. Distinguish the user topic from the operations alarm topic. | 24/11/2026 | 24/11/2026 | [SNS – Filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html) · [SNS – Message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) |
| Wednesday | Sketch the Sunday 20:00 report in Vietnam time. Start with profiles on GSI1 and separate the Python comparison of weekly totals from Bedrock’s commentary. | 25/11/2026 | 25/11/2026 | [Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [DynamoDB – Sparse indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general-sparse-indexes.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thursday | Review the GSI2 design for the daily 21:00 reminder. Consider a user with income, a user who just opted out and two triggers on the same day. | 26/11/2026 | 26/11/2026 | [Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [DynamoDB – Sparse indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general-sparse-indexes.html) · [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) |
| Friday | Review pytest cases using moto and mocks for stale versions, repeated confirmation and SNS failure after a write. List checks that still require AWS. | 27/11/2026 | 27/11/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [Moto – Mock AWS](https://docs.getmoto.org/en/latest/docs/getting_started.html) · [pytest – monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) |

### Achievements in Week 22:

* I can identify processed periods using weekly REPORT and daily REMINDER records. Even a single income entry suppresses that day’s reminder.
* I can explain how a notification may appear in the app even if SNS fails afterwards. I’d check the channels separately.
* The mock tests let me examine duplicate protection and recipient filtering. Confirming delivery still requires a real inbox.
