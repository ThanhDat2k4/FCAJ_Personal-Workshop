---
title: "Week 18 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.18. </b> "
---

### Week 18 Objectives:

* Turn a natural-language entry into an editable draft.
* Detect missing or invalid output.
* Handle request retries and repeated confirmations.

### Tasks to be carried out this week:

**[Proposed — to confirm]** Event dates are confirmed. Project tasks are provisionally assigned to the other dates.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Use “ăn sáng 12 nghìn, gửi xe 8 nghìn” to define two expected entries. Review how POST /expenses/text receives the sentence and date hint. | 26/10/2026 | 26/10/2026 | [Bedrock – Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Tuesday | Explore calling Nova Lite through Converse with an APAC inference profile. Separate system instructions from user input and supply dates to interpret “today” and “yesterday”. | 27/10/2026 | 27/10/2026 | [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) |
| Wednesday | Trace JSON code fence removal and date and amount validation. Inspect a mock case with missing fields to identify when review is required. | 28/10/2026 | 28/10/2026 | [Python – JSON](https://docs.python.org/3.12/library/json.html) · [Bedrock – Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |
| Thursday | Compare retries using the same Idempotency-Key during processing and after completion. Trace the deduplication record back to the original job. | 29/10/2026 | 29/10/2026 | [Lambda – Idempotency](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Friday | Follow draft editing and confirmation. Inspect the PREVIEW condition in the write transaction and the mock replay test. | 30/10/2026 | 30/10/2026 | [DynamoDB – TransactWriteItems](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) · [Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |
| Saturday | I attended FCAJ Community Day at Bitexco. The session AWS Lambda Web Functions – Rethinking Serverless Web Architecture prompted me to revisit how web requests reach Lambda. | 31/10/2026 | 31/10/2026 | [Event 4](../../4-eventparticipated/4.4-event4/) |

### Achievements in Week 18:

* I check each row after parsing the JSON. A correct total can still hide amounts assigned to the wrong purchases.
* I distinguish resubmitting text from confirming a draft twice. The first relies on a request key, the second on job state and an atomic write.
* I keep manual entry available when retries fail. Mock cases exercise error handling, while Vietnamese extraction accuracy requires a separate evaluation.
