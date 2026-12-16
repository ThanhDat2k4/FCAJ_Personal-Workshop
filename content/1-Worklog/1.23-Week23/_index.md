---
title: "Week 23 Worklog"
date: 2024-01-01
weight: 13
chapter: false
pre: " <b> 1.23. </b> "
---

### Week 23 Objectives:

* **[Proposed — to confirm]** I wanted each test to show both what the application should do and where to look to verify it.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Write end-to-end cases for text, receipt, and voice input. Record the expected API response or job state and the matching expense entry. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Session 2 | **[Proposed — to confirm]** Add cases for a receipt missing its total and a failed transcription. Define what the user should see and when no expense should be saved. | To confirm | To confirm | Suggested sources — [Receipt analysis with Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) · [Transcribe events](https://docs.aws.amazon.com/transcribe/latest/dg/monitoring-events.html) |
| Session 3 | **[Proposed — to confirm]** Compare expected DynamoDB records and dashboard totals for the same test user. Include data from a second user to check separation. | To confirm | To confirm | Suggested sources — [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · FinMate AI specification, v4 |
| Session 4 | **[Proposed — to confirm]** Plan checks for one threshold alert and one scheduled summary. Keep separate fields for the function log, publish result, and email received. | To confirm | To confirm | Suggested sources — [SNS email subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Session 5 | **[Proposed — to confirm]** Draft a test record with input, expected result, observed result, and evidence. Use timestamps and invocation identifiers to find the relevant logs. | To confirm | To confirm | Suggested sources — [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) · [Lambda metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) |

### Week 23 Achievements:

* **[Proposed — to confirm]** I can define expected API, database, and dashboard results for the three input flows without treating a drafted test as a completed run.
* **[Proposed — to confirm]** I know how to use a request or job identifier to find the relevant Lambda logs and investigate an unexpected result.
