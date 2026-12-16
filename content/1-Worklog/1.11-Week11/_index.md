---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* **[Proposed — to confirm]** I wanted to read the output of Textract and Transcribe and see where each service fits in a data entry flow.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Inspect the expected Textract input and output for a receipt. Mark fields for the merchant and total. | To confirm | To confirm | Suggested sources — [Receipt analysis with Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) |
| Session 2 | **[Proposed — to confirm]** Compare receipt summary fields with item lines. Pick one case where text or an amount needs to be checked against the image. | To confirm | To confirm | Suggested sources — [Receipt analysis with Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) |
| Session 3 | **[Proposed — to confirm]** Review the language and media settings for a Vietnamese transcription job. Identify what the job needs from S3. | To confirm | To confirm | Suggested sources — [Transcribe supported languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) · [Starting a transcription job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) |
| Session 4 | **[Proposed — to confirm]** Trace the job from submission to completion or failure. Identify where to read the output location when the job succeeds. | To confirm | To confirm | Suggested sources — [Starting a transcription job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Transcribe events](https://docs.aws.amazon.com/transcribe/latest/dg/monitoring-events.html) |
| Session 5 | **[Proposed — to confirm]** Compare a receipt image and an audio sample as data sources. List which extracted values require review before the application uses them. | To confirm | To confirm | Suggested sources — [Receipt analysis with Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) · [Transcribe supported languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) |

### Week 11 Achievements:

* **[Proposed — to confirm]** I can distinguish Textract summary fields from line items and identify which extracted values I would compare with the receipt.
* **[Proposed — to confirm]** I can explain how to check a batch transcription job’s status and locate the transcript before using it in another step.
