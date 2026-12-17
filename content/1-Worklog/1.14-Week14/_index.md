---
title: "Week 14 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.14. </b> "
---

### Week 14 Objectives:

* Separate browser requests, file events and scheduled work.
* Locate identity checks and transaction storage.
* Review permissions and cost drivers along each path.

### Tasks to be carried out this week:

**[Proposed — to confirm]** Event dates are confirmed. Project tasks are provisionally assigned to the other dates.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Trace a manual entry from React through API Gateway and Lambda to DynamoDB. Place Cognito at sign-in and mark where the API checks the token. | 28/09/2026 | 28/09/2026 | [API Gateway – Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Tuesday | I attended the AWS Cloud and AI Day Hanoi watch party at Bitexco in Ho Chi Minh City. I watched the livestream from Hanoi and covered Builders x AI in my event reflection. | 29/09/2026 | 29/09/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |
| Wednesday | In draw.io, separate the JWT sent to the API from the file sent to S3. Mark when the browser needs to poll for processing status. | 30/09/2026 | 30/09/2026 | [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thursday | Place Textract on the receipt path and Transcribe on the audio path. Compare file permissions and the cost of pages, audio duration and Bedrock tokens. | 01/10/2026 | 01/10/2026 | [Textract – Pricing](https://aws.amazon.com/textract/pricing/) · [Transcribe – Pricing](https://aws.amazon.com/transcribe/pricing/) · [Bedrock – Pricing](https://aws.amazon.com/bedrock/pricing/) |
| Friday | I attended Fireside Chat with Dr. Werner Vogels at 09:00 in Ho Chi Minh City. The story behind DynamoDB made me consider which reads the application would perform most often. | 02/10/2026 | 02/10/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |

### Achievements in Week 14:

* I can point out which requests finish with an API response and which leave a job to follow.
* I separated reminders and weekly reports from the browser session so they can run after the user closes the app.
* I can explain why receipt processing costs depend on page count while language processing also depends on token usage.
