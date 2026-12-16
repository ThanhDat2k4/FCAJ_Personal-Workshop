---
title: "Week 17 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.17. </b> "
---

### Week 17 Objectives:

* **[Proposed — to confirm]** I wanted the data model to answer common dashboard queries for one user and one month.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Map `USER#` partition keys to the application user and choose separate `EXPENSE#` and `BUDGET#` sort-key prefixes. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Create example keys for two users in two months. Include one transaction near a month boundary to clarify how the app assigns its month. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Session 3 | **[Proposed — to confirm]** Outline a query for one user’s monthly expenses. Compare expected results with the sample keys and confirm budget records stay outside that result. | To confirm | To confirm | Suggested sources — [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Session 4 | **[Proposed — to confirm]** Outline how a monthly budget is read and updated. Check that the operation addresses a single user and budget month. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Work out expected monthly totals and totals per category by hand. Use those values as the reference for the expense list response. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |

### Week 17 Achievements:

* **[Proposed — to confirm]** I can explain how transaction and budget records share a DynamoDB table and sketch the queries that distinguish them.
* **[Proposed — to confirm]** I can define test data that makes incorrect user grouping, month boundaries, or spending totals easier to spot.
