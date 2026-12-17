---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* **[Proposed — to confirm]** Identify the input event and Lambda handler.
* Read the mapping between an HTTP method and a function.
* Trace an invocation from its HTTP response to the logs.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Read the sample image function and identify its runtime, handler and input. Sketch what happens when an object arrives in S3. | 24/08/2026 | 24/08/2026 | [Lambda](https://000078.awsfcaj.com/vi/2-resize-image-function/2-1-create-lambda-function/) · [S3 event](https://000078.awsfcaj.com/vi/2-resize-image-function/2-4-test-lambda-function/) |
| Tuesday | Separate permission to invoke the function from its permission to read and write images. Match S3 actions to resources in the execution role. | 25/08/2026 | 25/08/2026 | [IAM policy](https://000078.awsfcaj.com/vi/2-resize-image-function/2-3-create-policy-access-s3/) · [IAM role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) |
| Wednesday | Review the API definition in the SAM example. Map an HTTP method and path to a function and locate the parameters in the proxy event. | 26/08/2026 | 26/08/2026 | [AWS SAM](https://000066.awsfcaj.com/vi/3-deployapp/3.2-backend/3.2.1-infrastructure/) · [Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Thursday | Draft a valid request and one missing a required field. Sketch the expected statusCode and body for each response. | 27/08/2026 | 27/08/2026 | [Lambda proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Friday | Read the Lambda START, END and REPORT lines. Match entries by RequestId and locate the duration of the example invocation. | 28/08/2026 | 28/08/2026 | [CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html) |

### Week 9 Achievements:

* **[Proposed — to confirm]** I can trace a method and path at API Gateway to the event the handler receives. With proxy integration, the function also sets the HTTP response code.
* If the function runs but cannot read an image, I’d check the execution role’s object permissions before changing the API.
* When invocations overlap, I can use RequestId to isolate one call and find its duration in the REPORT line.
