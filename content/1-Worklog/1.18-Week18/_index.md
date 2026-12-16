---
title: "Week 18 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.18. </b> "
---

### Week 18 Objectives:

* **[Proposed — to confirm]** I wanted a short Vietnamese sentence to become one or more expenses that the backend can validate before saving.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Collect sample text for one and two expenses, including shorthand such as `35k`. Write the expected VND amounts beside each input. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Calling the Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Session 2 | **[Proposed — to confirm]** Define the fields and allowed categories for each item. Write an expected output for the two-expense example. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Session 3 | **[Proposed — to confirm]** Draft checks for missing amounts, unsupported categories, and model output that cannot be parsed. State when the backend should decline to save a record. | To confirm | To confirm | Suggested sources — [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · FinMate AI specification, v4 |
| Session 4 | **[Proposed — to confirm]** Outline the request and response for `POST /expenses/text`. Check how the caller would know how many expenses were accepted. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Lambda proxy integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Session 5 | **[Proposed — to confirm]** Write a follow-up check with `GET /expenses` for the same user and month. Compare the expected item count and total with the original sentence. | To confirm | To confirm | Suggested sources — [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · FinMate AI specification, v4 |

### Week 18 Achievements:

* **[Proposed — to confirm]** I can turn Vietnamese expense examples into test cases for amounts, categories, and multiple transactions in one message.
* **[Proposed — to confirm]** I can describe what to validate in the model response before storing an expense and how to compare the API result with the saved items.
