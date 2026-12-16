---
title: "Week 21 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.21. </b> "
---

### Week 21 Objectives:

* **[Proposed — to confirm]** I wanted someone using a phone to enter an expense and see where the result appears.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Sketch the mobile sign-in and dashboard screens. Mark where the monthly budget, total, and recent transactions should appear. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Cognito authorizers for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| Session 2 | **[Proposed — to confirm]** Map the text input and result message to the expense API. Draft feedback for accepted, missing, or invalid input. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Lambda proxy integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Session 3 | **[Proposed — to confirm]** Map the camera and microphone controls to the upload flow. List what the interface should show when the browser denies permission or an upload is still pending. | To confirm | To confirm | Suggested sources — [MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) · [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Session 4 | **[Proposed — to confirm]** Prepare a small dataset with two categories and a monthly budget. Calculate the expected dashboard total, budget percentage, and category totals. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Session 5 | **[Proposed — to confirm]** Write a mobile walkthrough for text, receipt, and voice entry. Identify where to verify the final transaction and what status to show while voice processing is pending. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) |

### Week 21 Achievements:

* **[Proposed — to confirm]** I can map each input control to the service flow it starts and describe the feedback users need while an upload or transcription is pending.
* **[Proposed — to confirm]** I know how to compare the dashboard totals and category breakdown with a small set of known transactions.
