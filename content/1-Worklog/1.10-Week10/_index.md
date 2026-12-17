---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* **[Proposed — to confirm]** Follow account registration and confirmation.
* Identify the purpose of each token.
* Locate the authorization checks needed before returning data.

### Tasks to be carried out this week:

**[Proposed — to confirm]** Besides 2 September, I need to check the office holiday schedule to keep the correct session on 1 or 3 September.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Review the user pool and app client settings. Match registration fields to what users need to confirm before their first sign-in. | 31/08/2026 | 31/08/2026 | [User pool](https://000081.awsfcaj.com/vi/2-create-user-pool/) · [Cognito API](https://000081.awsfcaj.com/vi/3-create-api-and-lambda-function/) |
| Tuesday | The additional holiday is unconfirmed. If this was a study day, trace registration, confirmation and sign-in in the example and match them to the front-end screens. | 01/09/2026 | 01/09/2026 | [Cognito API](https://000081.awsfcaj.com/vi/3-create-api-and-lambda-function/) · [Frontend](https://000081.awsfcaj.com/vi/4-test-front-end/) · [National Day 2026](https://xaydungchinhsach.chinhphu.vn/thong-bao-lich-nghi-le-quoc-khanh-2026-119260729092042494.htm) |
| Wednesday | National Day holiday. No internship tasks scheduled. | 02/09/2026 | 02/09/2026 | [National Day 2026](https://xaydungchinhsach.chinhphu.vn/thong-bao-lich-nghi-le-quoc-khanh-2026-119260729092042494.htm) |
| Thursday | The additional holiday is unconfirmed. If this was a study day, compare ID and access tokens and locate the expiry claim in a sample JWT. | 03/09/2026 | 03/09/2026 | [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) · [National Day 2026](https://xaydungchinhsach.chinhphu.vn/thong-bao-lich-nghi-le-quoc-khanh-2026-119260729092042494.htm) |
| Friday | Review how a Cognito authorizer attaches to a REST method. Outline checks for a missing token, an expired token and a request for another user’s data. | 04/09/2026 | 04/09/2026 | [REST API authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |

### Week 10 Achievements:

* **[Proposed — to confirm]** I can distinguish the user pool that holds accounts from the app client settings used to connect the application to it.
* I can look for identity claims in an ID token and API scopes in an access token.
* I’d check both whether the token is valid and whether the caller may read this particular record. The application still needs to enforce ownership.
