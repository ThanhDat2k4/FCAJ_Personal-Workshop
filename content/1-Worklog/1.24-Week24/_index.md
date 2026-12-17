---
title: "Week 24 Worklog"
date: 2024-01-01
weight: 14
chapter: false
pre: " <b> 1.24. </b> "
---

### Week 24 Objectives:

* Match the diagram to invocation paths in SAM.
* Write checks readers can use to evaluate their own results.
* Prepare troubleshooting and lab cleanup instructions.

### Tasks to be carried out this week:

**[Proposed — to confirm]** This proposed schedule ends on 11 December. The scheduled checks describe how to verify a run.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Compare the architecture diagram with SAM function and event definitions. Group functions by REST, file processing and schedules, then explain how one function can serve multiple routes. | 07/12/2026 | 07/12/2026 | [SAM – Function](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-resource-function.html) · [API Gateway – Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) · [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html) |
| Tuesday | Draft checks for reminders and weekly reports. Select the correct FunctionName, time zone and observation window for Invocations and Errors, with a separate email check. | 08/12/2026 | 08/12/2026 | [Lambda – Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) · [SNS – Email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) |
| Wednesday | Review isolated lab setup, SAM checks and frontend values from stack outputs. Match the lab origin to port 5175 before sign-in. | 09/12/2026 | 09/12/2026 | [SAM validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) · [SAM build](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html) · [CloudFormation – Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) |
| Thursday | Prepare a bilingual demo covering two expenses, draft review, budget thresholds and weekly trends. Specify the starting ledger state so readers can predict the result. | 10/12/2026 | 10/12/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Friday | Review troubleshooting and cleanup instructions. Identify the account, test bucket and lab stack before any deletion step. List resources outside the stack, including Amplify Hosting, separately. | 11/12/2026 | 11/12/2026 | [S3 – Empty bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) · [CloudFormation – Delete stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) · [SAM delete](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-delete.html) |

### Achievements in Week 24:

* I can explain the diagram through three starting points, an API call, an uploaded file and a schedule. That helps me locate the right handler for a feature.
* I distinguish a Lambda invocation from delivery to a user. For email, I’d also check eligibility, the SNS subscription and the inbox.
* I use specific amounts and states as checkpoints in the guide. I also explain the limits of sample data, particularly when using synthetic audio in place of a real microphone.
