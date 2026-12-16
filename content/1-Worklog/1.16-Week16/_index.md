---
title: "Week 16 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.16. </b> "
---

### Week 16 Objectives:

* **[Proposed — to confirm]** I wanted protected requests to carry the caller’s identity so the backend can read and write the correct user’s data.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Map the registration, email confirmation, and sign-in steps. Identify the expected state after each one. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Locate the token in the protected request and map the authenticated `sub` claim to the application’s user ID. | To confirm | To confirm | Suggested sources — [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito user pool tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Session 3 | **[Proposed — to confirm]** Map the text expense, upload URL, expense list, and budget routes to their expected inputs and handlers. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Lambda proxy integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Session 4 | **[Proposed — to confirm]** Prepare valid, missing, and expired token cases. Note which responses should occur before a Lambda invocation. | To confirm | To confirm | Suggested sources — [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Lambda proxy integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Session 5 | **[Proposed — to confirm]** Draft a check that follows one accepted request to its Lambda logs without storing the token in screenshots or notes. | To confirm | To confirm | Suggested sources — [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) · [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |

### Week 16 Achievements:

* **[Proposed — to confirm]** I can explain how a Cognito sign-in leads to a protected API request and where the backend reads the authenticated user ID.
* **[Proposed — to confirm]** I know how to distinguish a request rejected by the authorizer from one accepted by the API but rejected by the Lambda handler.
