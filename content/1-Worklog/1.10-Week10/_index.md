---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Choose keys based on how users look up data.
* Trace a request from API Gateway to a Lambda function.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I read the Music table example. I identified the attributes of a song and the combination that distinguishes songs by the same artist. | 31/08/2026 | 31/08/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/1-introduce/1.1-corecomponentsofamazondynamodb/) · [Primary key](https://000060.awsfcaj.com/vi/1-introduce/1.2-primarykey/) |
| Tuesday | I reviewed how Query finds songs by artist. I then sketched a monthly expense lookup using a user ID in place of the artist and a date plus transaction ID in place of the song title. | 01/09/2026 | 01/09/2026 | [Query](https://000060.awsfcaj.com/vi/2-prerequiste/2.1-useawsmanagementconsole/2.1.6-querydata/) · [Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Query and Scan](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html) |
| Wednesday | National Day holiday. No internship tasks scheduled. | 02/09/2026 | 02/09/2026 | — |
| Thursday | I compared a sample event with the fields read by the image processing Lambda function and noted how to inspect a test invocation. | 03/09/2026 | 03/09/2026 | [Lambda](https://000078.awsfcaj.com/vi/2-resize-image-function/2-1-create-lambda-function/) · [Test event](https://000078.awsfcaj.com/vi/2-resize-image-function/2-4-test-lambda-function/) |
| Friday | I reviewed the API definition in the SAM example. I mapped an HTTP method and path to a function and locate the parameters in the proxy event. | 04/09/2026 | 04/09/2026 | [AWS SAM](https://000066.awsfcaj.com/vi/3-deployapp/3.2-backend/3.2.1-infrastructure/) · [Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |

### Achievements in Week 10:

* For a transaction table, I can use the user ID as the partition key and start the sort key with a YYYY-MM-DD date. A year and month prefix then lets me query one person’s expenses for a given month.
* If an API returns unexpected data, I can check the method and path first, then inspect the event Lambda receives and the response it returns.
