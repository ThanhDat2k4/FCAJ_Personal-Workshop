---
title: "Week 17 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.17. </b> "
---

### Week 17 Objectives:

* Define the transaction date and currency unit.
* Handle edits to an entry open in two sessions.
* Distinguish cash flow from budget usage.

### Tasks to be carried out this week:

**[Proposed — to confirm]** The dates assigned to individual tasks need confirmation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | List operations for each transaction type. Compare adding and deleting income with creating, editing and deleting expenses. | 19/10/2026 | 19/10/2026 | [DynamoDB – CRUD](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) · [API Gateway – Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Tuesday | Trace whole-VND validation and Decimal handling. Consider a purchase at 00:30 on the first day of a month in Vietnam while UTC is still in the previous month. | 20/10/2026 | 20/10/2026 | [Python – Decimal](https://docs.python.org/3.12/library/decimal.html) · [Python – zoneinfo](https://docs.python.org/3.12/library/zoneinfo.html) |
| Wednesday | Sketch moving a purchase to another month. Review the key change, version check and budget recalculation for the affected periods. | 21/10/2026 | 21/10/2026 | [DynamoDB – Optimistic locking](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBMapper.OptimisticLocking.html) · [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Thursday | Review deletion of a custom category that still has expenses. Trace the moveTo destination and how default categories are protected. | 22/10/2026 | 22/10/2026 | [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) · [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) |
| Friday | Work through a sample 25,000 VND limit. Calculate usage after expenses of 12,000 and 8,000 VND, then add 5,000 VND and consider a new income entry. | 23/10/2026 | 23/10/2026 | [Python – Decimal](https://docs.python.org/3.12/library/decimal.html) · [DynamoDB – Update expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html) |

### Achievements in Week 17:

* I use spentDate to assign a transaction to a period and createdAt to tell when it was entered. This explains where a backdated purchase appears.
* I use the version to detect stale edits across sessions. A 409 tells me to reload the current record before continuing.
* In the example, spending reaches 80% and then 100%. I include income in the net cash flow calculation, so receiving money leaves the spending percentage unchanged.
