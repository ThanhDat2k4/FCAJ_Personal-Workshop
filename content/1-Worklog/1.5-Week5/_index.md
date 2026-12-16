---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* **[Proposed — to confirm]** Amazon DynamoDB and access patterns. I wanted to pick keys based on the questions the application would ask, including how to retrieve one user’s records in order.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Review partition and sort keys with a small practice table. Check which combination identifies one item. | To confirm | To confirm | Suggested sources — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Write sample records for two users. Check that the sample keys keep their records distinguishable and ordered within each user’s partition. | To confirm | To confirm | Suggested sources — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Session 3 | **[Proposed — to confirm]** Run a query for one partition key and apply a sort-key condition. Compare the returned items with the small dataset prepared for the exercise. | To confirm | To confirm | Suggested sources — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) · [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Session 4 | **[Proposed — to confirm]** Compare the DynamoDB exercise with the RDS introduction. Use a concrete lookup to explain how relational and key-based designs would answer it. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon RDS](https://000005.awsfcaj.com/) · [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Review how a user’s transactions and budget could share a table. Sketch their keys and check which application queries the design supports. | To confirm | To confirm | Suggested sources — [Cloud Journey: DynamoDB](https://000060.awsfcaj.com/) |

### Week 5 Achievements:

* **[Proposed — to confirm]** I can explain how a DynamoDB partition key groups related items and how the sort key orders them within that group. Together, the two keys identify one item in a table with a composite primary key.
* **[Proposed — to confirm]** For FinMate AI, I can outline a monthly expense query using `USER#<id>` as the partition key and `EXPENSE#YYYY-MM` as the sort-key prefix. The prefix selects the user’s expenses for that month and skips budget records.
