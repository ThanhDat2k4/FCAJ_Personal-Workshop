---
title : "Architecture and data flow"
date : 2024-01-01 
weight : 1 
chapter : false
pre : " <b> 5.1. </b> "
---

# From a sentence to a ledger entry

![FinMate AI data flows and 15 Lambda functions](../../images/5-Workshop/finmate-ai.png)

[Open the original diagram](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/docs/architecture/FinMate-AI.png). Follow solid arrows for requests, dashed arrows for events or schedules and dotted arrows for reads, logs and metrics.

#### Three inputs, one review step

1. Amplify Hosting serves the React PWA over HTTPS. After sign-in the browser sends a JWT to API Gateway. The Cognito authorizer validates it and Lambda uses the `sub` claim to scope data access. Of 26 application operations, only `GET /health` allows anonymous access.
2. For text, Lambda calls Nova Lite through Amazon Bedrock and checks the response. For images and audio, the browser obtains a signed form and sends the file directly to S3. Large files bypass the API.
3. An image event triggers ReceiptFunction, which calls Textract. Audio starts a Transcribe batch job. EventBridge routes completion and failure to separate handlers. Bedrock normalizes the extracted content.
4. The app fetches a job by ID. In `PREVIEW` you can edit or discard the draft. On confirmation JobsFunction checks the state and records the expenses. Manual entries go straight to the expense API.

#### Reading a month in DynamoDB

Here is a sample saved item. A Query with `PK = USER#sample` and `begins_with(SK, 'EXPENSE#2026-12-')` selects one user’s December expenses. Continue with `LastEvaluatedKey` if another page exists.

~~~json
{"PK":"USER#sample","SK":"EXPENSE#2026-12-01#sample","spentDate":"2026-12-01","categoryId":"food","merchant":"Ăn sáng","amount":12000,"version":1}
~~~

`JOB#<jobId>` stores the draft with a 30-day TTL and asynchronous expiry. `PUT /me` adds or removes index keys when preferences change. GSI1 (PROFILE, ALL) supports weekly reports. GSI2 (REMINDER, KEYS_ONLY) selects users who enabled daily reminders. The reminder handler rechecks preferences before sending.

#### Mapping Lambda functions to triggers

There are nine API handlers, four media handlers and two scheduled functions. Each row lists a function and its triggers. OPTIONS is omitted.

| Lambda | Trigger | Timeout (s) |
|---|---|---:|
| MediaUploadFunction | `POST /upload-url` | 30 |
| TextExpenseFunction | `POST /expenses/text` | 30 |
| ExpenseCrudFunction | `GET /health` · `GET /expenses` · `POST /expenses` · `PATCH /expenses/{sk}` · `DELETE /expenses/{sk}` | 30 |
| JobsFunction | `GET /jobs/{jobId}` · `POST /jobs/{jobId}/confirm` · `POST /jobs/{jobId}/discard` | 30 |
| BudgetIncomeCategoryFunction | `GET /budget` · `PUT /budget` · `GET /income` · `POST /income` · `DELETE /income/{sk}` · `GET /categories` · `POST /categories` · `DELETE /categories/{id}` | 30 |
| SummaryExportFunction | `GET /summary` · `GET /export` · `GET /trends/weekly` | 30 |
| MeFunction | `GET /me` · `PUT /me` | 30 |
| NotificationsFunction | `GET /notifications` · `POST /notifications/read` | 30 |
| AccountDeleteFunction | `POST /account/delete` | 120 |
| ReceiptFunction | S3 receipts/ | 60 |
| StartVoiceFunction | S3 voices/ | 30 |
| TranscriptFunction | Transcribe COMPLETED | 60 |
| TranscribeFailedFunction | Transcribe FAILED | 30 |
| WeeklyAdvisorFunction | Scheduler Sun 20:00 | 120 |
| DailyReminderFunction | Scheduler 21:00 | 120 |

The functions use Python 3.12 and 256 MiB. CloudWatch collects logs and metrics. Two SNS topics separate user messages from operational alerts as described in [Testing and monitoring](../5.5-testing-and-monitoring/).

#### References

[API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) · [Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html)

---

[Workshop](../) · Next → [Prerequisites](../5.2-prerequisites/)
