---
title: "Week 19 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.19. </b> "
---

### Week 19 Objectives:

* Scope an upload to a single job.
* Separate upload failures from recognition errors.
* Identify fields to review before saving.

### Tasks to be carried out this week:

**[Proposed — to confirm]** The dates assigned to individual tasks need confirmation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Explore using Canvas to limit the longer edge to 2,000 pixels and export a JPEG. Check the MIME type and 5 MiB cap against the application’s upload conditions. | 02/11/2026 | 02/11/2026 | [MDN – Canvas toBlob](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob) · [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) |
| Tuesday | Trace POST /upload-url from job creation to the signed form. Check restrictions on key, type, size and the 300-second expiry. | 03/11/2026 | 03/11/2026 | [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [S3 – POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html) |
| Wednesday | Trace the FormData POST directly to S3. Review how an object under receipts/ triggers ReceiptFunction and which job state permits processing. | 04/11/2026 | 04/11/2026 | [MDN – FormData](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects) · [Lambda – S3 events](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Thursday | Compare summary fields with line items from AnalyzeExpense. Trace what goes to Bedrock when a receipt contains both unit prices and a total. | 05/11/2026 | 05/11/2026 | [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Friday | Compare editing and discarding a draft. Inspect the 180-day S3 image lifecycle and decide what to check after a lost upload response. | 06/11/2026 | 06/11/2026 | [S3 – Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) · [S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) |

### Achievements in Week 19:

* I can explain why the image travels directly to a private bucket. The API issues a POST form scoped to the intended upload.
* A 204 from S3 tells me the upload was accepted. I still need the job status to know whether receipt processing succeeded.
* I’d compare the draft amount with the receipt total before saving. I also distinguish discarding a draft from deleting the underlying S3 object.
