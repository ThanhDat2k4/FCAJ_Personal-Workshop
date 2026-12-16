---
title: "Week 19 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.19. </b> "
---

### Week 19 Objectives:

* **[Proposed — to confirm]** I wanted to check a receipt at each step from upload to the final expense record.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Outline how the upload route returns a URL for an authenticated user. Verify that the proposed object key starts with `receipts/` and identifies that user. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Session 2 | **[Proposed — to confirm]** Plan a sample image upload and identify which S3 notification should invoke the receipt handler. Check the uploaded object key against the notification. | To confirm | To confirm | Suggested sources — [Uploading with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) · [S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) |
| Session 3 | **[Proposed — to confirm]** Pick a readable receipt and mark the merchant, total, and line items on the image. Use them to check the expected `AnalyzeExpense` output. | To confirm | To confirm | Suggested sources — [Receipt analysis with Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) |
| Session 4 | **[Proposed — to confirm]** Prepare a receipt with a formatted amount such as `150.000đ` and a second one missing the total. Define the normalized amount and the expected handling for each. | To confirm | To confirm | Suggested sources — [Receipt analysis with Textract](https://docs.aws.amazon.com/textract/latest/dg/analyzing-document-expense.html) · [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Session 5 | **[Proposed — to confirm]** Write a check that follows a readable receipt to a stored expense. Compare its amount, category, and source with the expected values. | To confirm | To confirm | Suggested sources — [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) · FinMate AI specification, v4 |

### Week 19 Achievements:

* **[Proposed — to confirm]** I can explain how the upload URL, object key, and S3 notification connect the image to the receipt handler.
* **[Proposed — to confirm]** I can choose receipt fields to compare with the image and define what should happen when an essential field is missing.
