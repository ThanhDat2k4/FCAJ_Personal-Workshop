---
title: "Week 16 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.16. </b> "
---

### Week 16 Objectives:

* Trace a session from React to the API.
* Identify the source of identity trusted by the backend.
* Distinguish authentication failures from data access errors.

### Tasks to be carried out this week:

**[Proposed — to confirm]** The dates assigned to individual tasks need confirmation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Match registration and verification screens to Amplify Auth calls. Separate email verification from password sign-in. | 12/10/2026 | 12/10/2026 | [Amplify – Sign up](https://docs.amplify.aws/react/frontend/auth/sign-up/) · [Amplify – Sign in](https://docs.amplify.aws/react/frontend/auth/sign-in/) |
| Tuesday | Review the User Pool and App Client in SAM. Locate the outputs needed by the frontend configuration. | 13/10/2026 | 13/10/2026 | [Cognito – App clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) · [CloudFormation – Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) |
| Wednesday | Trace how the app retrieves an ID token from the session and sends it in Authorization. Compare GET /health and GET /me without a token. | 14/10/2026 | 14/10/2026 | [Cognito – ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Thursday | Trace how Lambda uses the Cognito sub claim to build a user key. Review how to paginate queries for ledger entries. | 15/10/2026 | 15/10/2026 | [Cognito – ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) · [DynamoDB – Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| Friday | Draft a two-account history check. Separate successful sign-in from verifying that each account sees only its own entries. | 16/10/2026 | 16/10/2026 | [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |

### Achievements in Week 16:

* I know API Gateway can reject a missing token with 401. I’d check the header before looking for a Lambda log.
* I use the authenticated sub to determine the ledger owner on the server. Hiding entries in the UI alone would leave the data exposed.
* I keep the QA account’s SRP sign-in result separate from email OTP delivery. Receiving a real code still needs its own evidence.
