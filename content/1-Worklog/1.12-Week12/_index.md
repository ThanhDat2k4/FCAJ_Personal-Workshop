---
title: "Week 12 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Distinguish generative models from document and speech recognition services.
* Design sample inputs and criteria for reviewing outputs.
* Decide what needs validation before an application saves a record.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I read the Amazon Bedrock overview and examine the role of foundation models. I compared summarizing a paragraph with extracting a fixed set of fields. | 14/09/2026 | 14/09/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) · [Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |
| Tuesday | I drafted a prompt for “ăn trưa 45 nghìn” (lunch for 45,000 VND) that asks for an amount, description and date. I specified how the model should represent a missing date. | 15/09/2026 | 15/09/2026 | [Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |
| Wednesday | I reviewed how Textract represents lines, tables and key-value pairs. I used a paper receipt example to distinguish the total from a single item’s price. | 16/09/2026 | 16/09/2026 | [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/how-it-works-analyzing.html) · [Textract – Invoices and receipts](https://docs.aws.amazon.com/textract/latest/dg/invoices-receipts.html) |
| Thursday | I followed an audio file from S3 through a Transcribe batch job. I inspected the transcript format and flag amounts that would need a second listen. | 17/09/2026 | 17/09/2026 | [Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/how-input.html) |
| Friday | I sketched three input paths for an expense app. I located the amount validation step and review how input and output tokens affect the cost of a token-priced model. | 18/09/2026 | 18/09/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) · [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) · [Prompt design](https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html) |

### Achievements in Week 12:

* I can choose Textract for documents, Transcribe for speech and a model on Bedrock to interpret the resulting text when needed.
* For the lunch example, I can normalize the amount to 45,000 VND and leave the date blank. A correctly formatted response can still contain inaccurate values.
* For FinMate AI, I’d start with a few short inputs and expected answers. Missing amounts and competing numbers would help me decide when to ask the user for clarification.
