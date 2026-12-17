---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* **[Proposed — to confirm]** Describe data in terms of tables, items and attributes.
* Choose keys around the questions the application needs to answer.
* Compare how much data different lookup methods read.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Read the Music table example. Identify the attributes of a song and the combination that distinguishes songs by the same artist. | 17/08/2026 | 17/08/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.1-corecomponentsofamazondynamodb/) · [Primary key](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) |
| Tuesday | Follow a song insertion and an album update. Separate the keys used to locate the item from the attribute being changed. | 18/08/2026 | 18/08/2026 | [PutItem](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.3-writedata/) · [UpdateItem](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.5-updatedata/) |
| Wednesday | Trace a query by artist and narrow it by song title. Compare it with a filtered scan when only a small subset is needed. | 19/08/2026 | 19/08/2026 | [Query](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.6-querydata/) · [Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Query & Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html) |
| Thursday | Consider looking up an album without knowing the artist. Review a secondary index query and the additional data the index would store. | 20/08/2026 | 20/08/2026 | [GSI](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.8-querytheglobalsecondaryindex/) · [Secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Friday | Draft an expense table on paper with a user ID and a date plus transaction ID. Write a monthly key condition and compare capacity modes for a variable write rate. | 21/08/2026 | 21/08/2026 | [Primary key](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) · [Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Capacity modes](https://000060.awsfcaj.com/vi/1-introduce/1.6-readwritecapacitymode/) |

### Week 8 Achievements:

* **[Proposed — to confirm]** I can use a partition key to group related items and a sort key to order and distinguish items within that group.
* For a use case like FinMate AI, I could use a user ID as the partition key and a value such as 2026-08-17#A01 as the sort key. A begins_with condition on 2026-08 would select that user’s August transactions.
* I know a scan filter discards results after reading them. For a frequent alternative lookup, I’d weigh the benefits of an index against its write cost.
