---
title: "Week 13 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.13. </b> "
---

### Week 13 Objectives:

* Identify when students are likely to miss an expense.
* Decide which tasks belong in the first release.
* Define checks for each input method.

### Tasks to be carried out this week:

**[Proposed — to confirm]** The dates assigned to individual tasks need confirmation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Sketch a student paying 12,000 VND for breakfast and 8,000 VND for parking. Consider why filling in two forms might lead to a missed entry. | 21/09/2026 | 21/09/2026 | [AWS – Customer needs](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/ops_priorities_ext_cust_needs.html) |
| Tuesday | Separate income entry from expense tracking. List what a student would need to find a purchase at the end of the month. | 22/09/2026 | 22/09/2026 | [DynamoDB – Access patterns](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-foundations.html) · [DynamoDB – Sort keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-sort-keys.html) |
| Wednesday | Compare manual entry with typing a sentence, photographing a receipt and recording speech. Mark where the user checks the amount in each flow. | 23/09/2026 | 23/09/2026 | [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Thursday | Write acceptance criteria for the breakfast and parking example. Expect two draft rows and a 20,000 VND increase only after a single confirmation. | 24/09/2026 | 24/09/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) |
| Friday | Organize the proposal around the need, input choices and expected ledger entries. Keep the scope to user-provided data and exclude bank synchronization. | 25/09/2026 | 25/09/2026 | [AWS Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [AWS – Web application](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/web-application.html) |

### Achievements in Week 13:

* I can use one example to check both row count and total. A single combined entry would give the right total but hide the parking expense.
* I chose a form for income and four ways to record expenses. This gave me a clear purpose for each screen.
* I use this scenario to explain the design. Measuring actual time savings would require observations from users.
