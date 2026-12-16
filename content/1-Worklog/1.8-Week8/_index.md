---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* **[Proposed — to confirm]** I wanted to understand what happens between a user signing in and an API accepting their request.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Map the user pool, app client, and sign-in steps in the Cloud Journey example. Mark where the client receives tokens. | To confirm | To confirm | Suggested sources — [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Compare the purpose and lifetime of ID, access, and refresh tokens using the examples in the guide. | To confirm | To confirm | Suggested sources — [Cognito user pool tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Session 3 | **[Proposed — to confirm]** Trace how a Cognito user pool authorizer is associated with a protected REST API method. Identify the request header carrying the token. | To confirm | To confirm | Suggested sources — [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cloud Journey: Cognito](https://000081.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Prepare requests with a valid, missing, and expired token for the same protected route. List the expected response for each. | To confirm | To confirm | Suggested sources — [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito user pool tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Session 5 | **[Proposed — to confirm]** Sketch the sign-in and API request flow. Note which caller information the backend can read after the authorizer accepts the token. | To confirm | To confirm | Suggested sources — [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito user pool tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |

### Week 8 Achievements:

* **[Proposed — to confirm]** I can describe what a user pool and an app client do and distinguish ID, access, and refresh tokens by purpose.
* **[Proposed — to confirm]** I can follow a token from sign-in to the API authorizer and predict how a protected route should respond when the token is missing or expired.
