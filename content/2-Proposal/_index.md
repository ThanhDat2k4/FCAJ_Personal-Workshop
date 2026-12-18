---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# FinMate AI
## Managing student income and expenses on AWS

### 1. Executive summary

Breakfast cost me 12,000 VND and parking another 8,000 VND. By evening I could still remember the total, but entering 20,000 VND under food would hide the cost of parking. That small discrepancy shaped my proposal for FinMate AI. Students should be able to describe several purchases in one sentence and still see each expense in the right category at the end of the month.

I propose a web app where students record income and expenses manually or capture expenses from text, a receipt photo or speech. AI prepares a draft for review. Budget calculations and reports use saved entries, so a student can trace an unexpected total back to the underlying purchases.

[Try FinMate AI](https://production.d2bw882qh0vi8h.amplifyapp.com/) · [Open the workshop](../5-workshop/)

### 2. Objectives and scope

The first release should help a student answer three questions. How much came in this month? Where did it go? How much of my budget is left? I use the following scenarios to check each part of the design.

| Area | First release | Acceptance check |
|---|---|---|
| Accounts | Sign-in, preferences and account deletion | A protected route returns 401 without a token. User B cannot read user A’s entries. |
| Ledger | Add and delete income, manage expenses and categories | In an empty ledger, 120,000 VND in income and 20,000 VND in expenses leave a net balance of 100,000 VND. |
| Quick entry | Generate, edit, discard and confirm expense drafts | Discarding preserves the total. Confirming the same draft twice posts its entries once. |
| Tracking | Monthly budgets, weekly trends, exports, notifications and optional reminders | Reconcile totals with the ledger and check alerts at 80% and 100% of the budget. |

**Scope boundary.** Students enter their own income and set their own budgets. Bank synchronization, payments, investing and personalized financial advice are outside this workshop. The evaluation focuses on ledger accuracy and traceability. Measuring time saved would require a separate study with students.

### 3. Problem statement

| Situation | Consequence | Design response |
|---|---|---|
| Forgetting parking fees after class | Small expenses go missing | Offer voice capture and an optional evening reminder. |
| Repeated form entry | Students combine food and travel | Split a sentence into individually editable entries. |
| A receipt shows both total due and cash tendered | Extraction may select the wrong amount | Let the student inspect and correct the amount before posting. |
| Checking a balance only at month end | Overspending becomes visible too late | Show budget usage alongside history and weekly trends. |
| Shared infrastructure | An incorrect lookup could expose personal spending | Scope queries to the authenticated identity and check draft ownership. |

### 4. Proposed user journey

After signing in, I enter a 120,000 VND allowance manually and set a test budget of 25,000 VND. The allowance affects my net balance. The budget represents how much I intend to spend.

1. I type **“Ăn sáng 12 nghìn, gửi xe 8 nghìn”**. The preview should show breakfast and parking separately, each with its own amount and category.
2. I check the date and amounts. If I discard the draft, history should show the original total. If I confirm it, spending should rise by exactly 20,000 VND.
3. Starting from an empty ledger, I now have 100,000 VND left from my allowance and 5,000 VND left in my budget. I check for the 80% alert, then enter another 5,000 VND to reach 100%.

I chose serverless services because a ledger update is short while transcription can take several seconds. Lambda handles individual requests and transcription runs independently. The app therefore needs to show progress and help users avoid resubmitting a file on a slow connection.

### 5. Architecture and data flow

![FinMate AI architecture with 15 Lambda functions](../images/5-Workshop/finmate-ai.png)

The workshop uses the same diagram. Start at the browser and follow solid arrows for direct requests and dashed arrows for events or schedules. The main stack runs in Singapore (`ap-southeast-1`). Nova Lite uses an APAC inference profile, so a data residency review must also consider destination Regions.

[Full diagram](../images/5-Workshop/finmate-ai.png) · [AWS SAM template](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/template.yaml)

| Component | Role and rationale |
|---|---|
| AWS Amplify Hosting | Serves the React PWA over HTTPS so the browser can request microphone access. |
| Amazon Cognito + Amazon API Gateway | Validate JWTs before routing REST requests to business logic. Only GET /health permits anonymous access. |
| AWS Lambda + AWS IAM | Separate permissions and timeouts for jobs such as issuing upload forms and reading receipts. |
| Amazon DynamoDB | Stores transactions, versions and job states. User and date keys support monthly queries. |
| Amazon S3 | Accepts direct browser uploads to keep file payloads off the API. |
| Amazon Textract + Amazon Transcribe | Extract receipt fields and transcribe recordings for downstream processing. |
| Amazon Bedrock | Nova Lite interprets Vietnamese phrasing and structures expenses for application validation. |
| Amazon EventBridge + Scheduler | Route transcription outcomes and trigger daily reminders and weekly summaries. |
| Amazon CloudWatch + Amazon SNS | Track errors and duration. Separate topics handle user messages and operational alerts. |
| AWS SAM + AWS CloudFormation | Define the backend, permissions and triggers together for repeatable lab deployments. |

#### From request to record

1. **Sign-in.** The browser sends a JWT. Once API Gateway validates it, Lambda uses the `sub` claim to construct `USER#<sub>`.
2. **Manual entry.** The form sends income or expenses directly to the API. A December expense query uses the sort key prefix `EXPENSE#2026-12-` within the user’s partition. A returned `LastEvaluatedKey` indicates another page to read.
3. **Text.** Lambda calls Bedrock during the request. Application code checks the structure, amounts and categories before returning a draft. Retrying with the same idempotency key retrieves the same job.
4. **Receipts.** The API issues a signed POST form valid for 300 seconds with key, type and size constraints. The browser uploads to S3. An event under `receipts/` triggers a Lambda call to Textract, followed by Bedrock normalization. HTTP 204 confirms the upload.
5. **Voice.** A file under `voices/` starts Transcribe Batch. EventBridge routes completion and failure to separate handlers. The browser polls roughly every two seconds for 60 seconds. If polling stops, look up the job ID before recording again.
6. **Confirmation and reporting.** At `PREVIEW`, the user can edit or discard a draft. On confirmation the backend checks ownership and state before writing. Reports read the ledger. GSI1 supports weekly summaries and GSI2 selects users who opted into daily reminders. The handler rechecks preferences before delivery.

#### Responsibilities of the 15 Lambda functions

| Group | SAM functions | Responsibilities in the same order |
|---|---|---|
| API | MediaUploadFunction, TextExpenseFunction, JobsFunction | Issue upload forms, parse text, retrieve and confirm or discard drafts. |
| API | ExpenseCrudFunction, BudgetIncomeCategoryFunction, SummaryExportFunction | Handle expenses and health checks, manage budgets/income/categories, summarize and export data. |
| API | MeFunction, NotificationsFunction, AccountDeleteFunction | Manage preferences, retrieve and mark notifications as read, delete accounts. |
| S3 | ReceiptFunction, StartVoiceFunction | Process receipts, start transcription. |
| EventBridge | TranscriptFunction, TranscribeFailedFunction | Process completed transcripts, record failed jobs. |
| Scheduler | WeeklyAdvisorFunction, DailyReminderFunction | Generate the Sunday summary at 20:00 and daily reminder at 21:00 Vietnam time. |

[Architecture and triggers](../5-workshop/5.1-architecture/) · [AWS Console evidence](../5-workshop/5.3-backend-deployment/5.3.2-resource-verification/)

### 6. Implementation timeline

Each week links to its worklog. Dates use day/month in 2026. The last column identifies the deliverable to review before moving on.

| Week | Dates | Main task | Deliverable |
|---|---|---|---|
| [13](../1-worklog/1.13-week13/) | 21/09–25/09 | Study student spending habits | MVP scope and acceptance cases |
| [14](../1-worklog/1.14-week14/) | 28/09–02/10 | Separate requests, file events and schedules | Flow diagram and permission boundaries |
| [15](../1-worklog/1.15-week15/) | 05/10–09/10 | Set up tooling, SAM and DynamoDB | Infrastructure template and key design |
| [16](../1-worklog/1.16-week16/) | 12/10–16/10 | Connect Cognito and the API | Requests with and without tokens |
| [17](../1-worklog/1.17-week17/) | 19/10–23/10 | Implement entries, categories and budgets | Monthly ledger and reconciliation |
| [18](../1-worklog/1.18-week18/) | 26/10–31/10 | Parse multiple expenses in Vietnamese | Editable text draft |
| [19](../1-worklog/1.19-week19/) | 02/11–06/11 | Integrate S3 and Textract | Receipt-to-draft flow |
| [20](../1-worklog/1.20-week20/) | 09/11–13/11 | Handle Transcribe events | Completion and failure paths |
| [21](../1-worklog/1.21-week21/) | 16/11–21/11 | Connect the React PWA | History and weekly trends |
| [22](../1-worklog/1.22-week22/) | 23/11–27/11 | Test thresholds and reminders | Mock SNS test cases |
| [23](../1-worklog/1.23-week23/) | 30/11–05/12 | Release in Singapore and check the app | AWS deployment and estimate |
| [24](../1-worklog/1.24-week24/) | 07/12–11/12 | Review permissions, costs and operations | Workshop, demo and cleanup guide |

### 7. Cost estimate

**Singapore · USD 13.05 per month before tax**, or about **USD 156.60 per year** using the rounded monthly amount for 12 months. I use the November 2026 project scenario so readers can compare it with the workshop. Actual charges depend on usage and remaining allowances.

Assume 100 monthly active users over 30 days, four Sundays, 40 reminder subscribers and an average of 20 eligible users daily. The estimate counts API requests and database units. A single transaction can involve several requests, especially during polling. The model leaves the number of ledger entries open. M means one million.

| Service and pricing | Monthly usage | Rate and calculation (USD) | USD/month |
|---|---|---|---:|
| [Textract](https://aws.amazon.com/textract/pricing/) | AnalyzeExpense | 1,000 pages × 0.01 | 10.00000 |
| [Transcribe](https://aws.amazon.com/transcribe/pricing/) | Batch · 125 min | 125 × 60 × 0.0001 | 0.75000 |
| [API Gateway](https://aws.amazon.com/api-gateway/pricing/) | REST | 25,000 × 4.25/M | 0.10625 |
| [Cognito](https://aws.amazon.com/cognito/pricing/) | Essentials · 100 MAU | 0 × 0.015 | 0.00000 |
| [Lambda](https://aws.amazon.com/lambda/pricing/) | x86 · 12,560 GB-s | 50,030 × 0.20/M + 12,560 × 0.0000166667 | 0.21934 |
| [Bedrock](https://aws.amazon.com/bedrock/pricing/) | Nova Lite · 5,400 × (900 in + 200 out) | 4.86M × 0.081/M + 1.08M × 0.324/M | 0.74358 |
| [S3](https://aws.amazon.com/s3/pricing/) | Standard · 1.50 GB, 2,000 PUT/POST, 3,000 GET | 1.5 × 0.025 + 2 × 0.005 + 0.3 × 0.004 | 0.04870 |
| [DynamoDB](https://aws.amazon.com/dynamodb/pricing/on-demand/) | 22,560 WRU + 107,600 RRU | 22,560 × 0.71/M + 107,600 × 0.1425/M | 0.03135 |
| [Scheduler](https://aws.amazon.com/eventbridge/pricing/) | 30 + 4 | 0 × 1.25/M | 0.00000 |
| [SNS](https://aws.amazon.com/sns/pricing/) | 850 email, < 1M requests | 0 × 2/100,000 + 0 × 0.50/M | 0.00000 |
| [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) | 1.05 GB in, 0.50 GB stored, 1 alarm | 1.05 × 0.70 + 0.50 × 0.03 + 1 × 0.10 | 0.85000 |
| [Internet egress](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer) | 0.30 GB | 0 GB billable | 0.00000 |
| [Amplify Hosting](https://aws.amazon.com/amplify/pricing/) | 2 GB out, 0.001 GB stored | 2 × 0.15 + 0.001 × 0.023 | 0.30002 |

**Reading the estimate.** Lambda and CloudWatch use standard rates with 14-day log retention. Zero rows assume sufficient allowances for Cognito, 34 Scheduler invocations, SNS and 0.30 GB of outbound traffic. The model also assumes that 0.25 GB of table storage and 0.001 GB for GSI2 fit within the DynamoDB allowance. Figures precede AWS Credits. Reprice excess usage when Free Tier allowances run out. Initial index creation, point-in-time recovery (PITR), extra retries and taxes are excluded.

**First cost lever.** Processing 1,000 receipt pages costs USD 10. At 500 pages with all other inputs fixed, the estimate drops to about USD 8.05 per month. I would encourage text entry for simple purchases, reopen existing drafts before uploading again and track page counts. The app limits each user to 30 AI jobs per day. I propose AWS Budgets alerts for actual and forecast spending, followed by a service-level review in Cost Explorer after the lab.

[Project estimate](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/docs/cost.md) · [Workshop breakdown](../5-workshop/5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/) · [AWS Pricing Calculator](https://calculator.aws/)

### 8. Risks and mitigation

These qualitative ratings reflect the workshop scenario. My first priorities are preventing data exposure and inaccurate ledger entries.

| Risk | Likelihood | Impact | Controls and checks |
|---|---|---|---|
| Incorrect amount or category | Medium | High | Allow draft edits. Test two amounts and missing units. |
| Blurred receipt or multiple totals | Medium | High | Compare with the original, retake the photo or enter manually. |
| Background noise | Medium | Medium | Check amounts before saving. Add crowded-room microphone tests. |
| Slow transcription or throttling | Medium | Medium | Look up the job, inspect FAILED events and limit retries. |
| Retry after connection loss | Medium | High | Reuse the request key. Check that a second confirmation returns 409 with the same total. |
| Cross-account access or broad IAM permissions | Low | High | Test two users, review resource permissions per function and mask JWTs in screenshots. |
| SNS fails after a write | Medium | Medium | Check the saved entry first. Retry notification delivery independently of posting the expense. |
| OCR and log costs rise | Medium | High | Monitor page counts, enforce job limits and review retention. |
| Frontend and API configuration drift | Medium | High | Match the URL, Region, app client and CORS settings to stack outputs. Check sign-in and API access after each release. |
| Accidental deletion or orphaned resources | Low | High | Verify the account and lab stack, wait for jobs to finish and inventory S3, Amplify and logs before and after cleanup. |

### 9. AWS Well-Architected review

| Pillar | Current design | Next review |
|---|---|---|
| Operational excellence | SAM manages the backend. TextErrorsAlarm watches for at least one TextExpenseFunction error in five minutes. | Add API 5XX monitoring because a handler can return HTTP 500 while Lambda records a successful invocation. |
| Security | JWTs, keys scoped by sub, private S3 and expiring upload forms. | Try another user’s job ID and review permitted Bedrock inference Regions. |
| Reliability | Job state and version conditions protect writes. | Rehearse data recovery and time the process before setting recovery commitments. |
| Performance efficiency | Direct S3 uploads, asynchronous transcription and on-demand DynamoDB. | Measure latency by file size, check pagination and inspect throttles before tuning Lambda memory. |
| Cost optimization | Daily AI quotas and 14-day logs. | Compare actual OCR pages and token counts with monthly assumptions. |
| Sustainability | Resize images to a maximum long edge of 2,000 px and cap recordings at 60 seconds. S3 lifecycle rules cover media at 180 days and transcripts at seven days. | Measure transferred bytes and repeat uploads, then review retention against actual needs. |

### 10. Expected outcomes and evidence

Participants should be able to deploy the backend from source, connect the frontend, trace an expense into a report and retire the lab environment. I use the observations below as reference points for a repeat deployment.

| Test scope | Recorded result |
|---|---|
| Local and mocked | 76 pytest cases passed on Python 3.12. Mock SNS tests covered the 80% and 100% thresholds and recipient filtering. Inbox delivery requires a separate check. |
| Live AWS API | Missing credentials returned 401. A repeated confirmation returned 409. A separate run with 120,000 VND of income and 30,000 VND of expenses yielded 90,000 VND net. |
| Sample files | From the S3 response to the API returning a draft, a JPEG took 6.2 seconds and synthetic WebM audio took 16.6 seconds. These are individual observations. |
| Browser | A Chrome session on Amplify covered sign-in, manual entries, trends and discarding a 40,000 VND receipt draft. |

[Prerequisites](../5-workshop/5.2-prerequisites/) · [SAM deployment](../5-workshop/5.3-backend-deployment/5.3.1-sam-deployment/) · [Frontend and demo](../5-workshop/5.4-frontend-and-features/) · [Testing and CloudWatch](../5-workshop/5.5-testing-and-monitoring/) · [Cleanup](../5-workshop/5.6-resource-cleanup/)

### 11. Future improvements

I would test colloquial Vietnamese amounts, folded receipts and recordings from a busy cafeteria. For each group, I would count how many drafts need amount, category or date corrections. If blurry images account for most errors, I would improve retake guidance before considering a different model. For operations, I propose alerts for stalled jobs and controlled notification retries.

### 12. Conclusion

For the opening example, a student should be able to find both breakfast and parking and explain why the app reports 80% of the budget used. That gives the workshop a concrete test of feasibility. Starting with a single sentence, participants can trace the API request, inspect the saved records and explain what each input method costs.

### 13. References

- [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [API Gateway + Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [DynamoDB Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · [Bedrock inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/) · [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) · [Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)
- [AWS Price List](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json) · [AWS Free Tier](https://aws.amazon.com/free/) · [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
