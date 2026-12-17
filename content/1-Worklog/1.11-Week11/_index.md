---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Distinguish signing in from checking access to individual records.
* Read how a serverless application defines functions and their triggers.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I reviewed the user pool and app client settings. I matched registration fields to what users need to verify before their first sign-in. | 07/09/2026 | 07/09/2026 | [User pool](https://000081.awsfcaj.com/vi/2-create-user-pool/) · [Cognito API](https://000081.awsfcaj.com/vi/3-create-api-and-lambda-function/) |
| Tuesday | I followed the sign-up, confirmation and sign-in screens. I looked for identity and expiry claims in a sample token to understand what the app sends to the API. | 08/09/2026 | 08/09/2026 | [Frontend](https://000081.awsfcaj.com/vi/4-test-front-end/) · [Cognito tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Wednesday | I reviewed how a Cognito authorizer attaches to a REST method. I outlined checks for a missing token, an expired token and a request for another user’s data. | 09/09/2026 | 09/09/2026 | [REST API authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| Thursday | I read an EventBridge pattern using source and detail-type. I compared event selection with the example of SNS delivering one order to multiple SQS queues. | 10/09/2026 | 10/09/2026 | [EventBridge patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) · [SNS fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) |
| Friday | I matched API paths in an AWS SAM template to their handlers and marked what I would change to support another method on the same path. | 11/09/2026 | 11/09/2026 | [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) · [Backend](https://000066.awsfcaj.com/vi/3-deployapp/3.2-backend/3.2.1-infrastructure/) |

### Achievements in Week 11:

* I can explain why a signed-in user may still be denied access to another person’s transaction. After token validation, the app must check who owns the record.
* I can trace an HTTP request to its handler in a SAM template. For EventBridge, I would check whether the event matches the rule before investigating the target.
