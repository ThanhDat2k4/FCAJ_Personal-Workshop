---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* **[Proposed — to confirm]** Serverless APIs with Lambda and API Gateway. I wanted to trace a request through a small serverless backend and learn where to look when the response is different from what I expected.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Follow the Serverless Bookstore exercise to identify what Lambda, S3, and DynamoDB each do. Sketch where an input is handled and where data is stored. | To confirm | To confirm | Suggested sources — [Cloud Journey: Serverless Bookstore](https://000078.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Use a sample event to invoke a lab function. Check its response and look for the matching invocation in CloudWatch Logs. | To confirm | To confirm | Suggested sources — [Cloud Journey: Serverless Bookstore](https://000078.awsfcaj.com/) |
| Session 3 | **[Proposed — to confirm]** Review how API Gateway routes a request to Lambda. Use a sample request to check the response body and HTTP status. | To confirm | To confirm | Suggested sources — [Cloud Journey: Lambda, API Gateway, and SAM](https://000066.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Read the Cognito lab and trace how a user signs in before calling a protected API. Identify where the token enters the request. | To confirm | To confirm | Suggested sources — [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Review the AWS SAM template structure and the lab cleanup section. Identify resources to verify after cleanup and collect the API example for the workshop draft. | To confirm | To confirm | Suggested sources — [Cloud Journey: Lambda, API Gateway, and SAM](https://000066.awsfcaj.com/) · [SAM template validation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) |

### Week 6 Achievements:

* **[Proposed — to confirm]** I can trace a request from an API Gateway route to its Lambda handler and explain how the handler’s output becomes an HTTP status and response body in a Lambda proxy integration.
* **[Proposed — to confirm]** I can explain how a caller signs in through Cognito and sends a token in the `Authorization` header. API Gateway’s Cognito authorizer checks it before the request reaches a protected Lambda integration.
* **[Proposed — to confirm]** If an API response looks wrong, I know how to narrow down the relevant Lambda invocation in CloudWatch Logs using the function’s log group, the invocation time, and the Lambda request ID if I have it.
