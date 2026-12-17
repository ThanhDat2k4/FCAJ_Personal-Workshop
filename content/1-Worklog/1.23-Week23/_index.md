---
title: "Week 23 Worklog"
date: 2024-01-01
weight: 13
chapter: false
pre: " <b> 1.23. </b> "
---

### Week 23 Objectives:

* Match the deployed infrastructure to the frontend configuration.
* Check the API, ledger and drafts on AWS.
* Separate application checks from operational alert tests.

### Tasks to be carried out this week:

**[Proposed — to confirm]** 30 November and 5 December are confirmed. I grouped the release checks under 1–4 December by topic because the records do not date each individual test. The release results and estimates come from the FinMate AI project records (sections 16, 20 and 21). The links below describe the underlying services.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I updated GSI2, deployed the stack in Singapore and released the frontend ZIP through Amplify Hosting. After updating AppOrigin, I tested the alarm route with SetAlarmState at 22:34. The action succeeded and the recipient confirmed the email. | 30/11/2026 | 30/11/2026 | [SAM deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · [Amplify – Manual deploys](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html) · [CloudWatch – SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html) |
| Tuesday | Compare release checks with Cognito and CORS settings. The records show successful SRP sign-in, a 200 preflight response and a 401 from a protected API without a token. | 01/12/2026 | 01/12/2026 | [Amplify – Sign in](https://docs.amplify.aws/react/frontend/auth/sign-in/) · [API Gateway – CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Wednesday | Compare the API results with a test ledger containing 120,000 VND in income and 30,000 VND in expenses. Check the repeated key, second confirmation and both in-app budget notices. | 02/12/2026 | 02/12/2026 | [Lambda – Idempotency](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thursday | Compare two release samples from the S3 204 response to draft availability. The JPEG produced 40,000 VND in 6.2 seconds. Synthetic WebM produced 12,000 and 8,000 VND in 16.6 seconds. | 03/12/2026 | 03/12/2026 | [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) |
| Friday | Review the Chrome checks from sign-in to discarding a receipt draft and the cleanup of two QA accounts. Compare the November estimate with its assumption of 1,000 receipt pages. | 04/12/2026 | 04/12/2026 | [Cognito – AdminDeleteUser](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminDeleteUser.html) · [Textract – Pricing](https://aws.amazon.com/textract/pricing/) |
| Saturday | I attended AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City. I initially struggled with Kiro Crew. During the 90-minute Build Time challenge, I used Kiro and the Agent Works workflow to complete all required features of the Take Ownership full-stack store and submit my entry. | 05/12/2026 | 05/12/2026 | [Event 6](../../4-eventparticipated/4.6-event6/) · [Take Ownership](https://github.com/ThanhDat2k4/take-ownership-Thanhdat) |

### Achievements in Week 23:

* I reconciled the API case to 90,000 VND net income. Reusing the key returned the original job, while confirming twice returned 409. Both the 80% and 100% notices appeared in the app.
* The manual test on 30 November confirmed the system alert path to the inbox. I would still check HTTP 500 responses handled inside the function separately.
* I distinguish the initial 202 response from completed deletion. The records show Cognito returning UserNotFound after the worker processed both QA accounts.
* I treat the pre-tax figure of USD 13.05 per month as an estimate. The November assumptions allocate USD 10 to 1,000 Textract pages alone.
