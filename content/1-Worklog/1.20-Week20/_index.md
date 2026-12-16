---
title: "Week 20 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.20. </b> "
---

### Week 20 Objectives:

* **[Proposed — to confirm]** I wanted a voice recording to produce expenses after transcription, with a way to tell whether processing is still pending.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Plan an upload for a short Vietnamese recording. Check that the example key uses the `voices/` prefix and preserves the selected media type. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [Uploading with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Session 2 | **[Proposed — to confirm]** Draft the inputs for a Vietnamese batch transcription job, including its job name and output location. Note how to look up its state. | To confirm | To confirm | Suggested sources — [Starting a transcription job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Transcribe supported languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) |
| Session 3 | **[Proposed — to confirm]** Draft an EventBridge rule for a completed Transcribe job. Compare the expected match for a completed event with a failed event. | To confirm | To confirm | Suggested sources — [Transcribe events](https://docs.aws.amazon.com/transcribe/latest/dg/monitoring-events.html) · [EventBridge event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) |
| Session 4 | **[Proposed — to confirm]** Trace a sample job ID to the transcript JSON and the processing log. Identify where the check stops if no transcript is produced. | To confirm | To confirm | Suggested sources — [Starting a transcription job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Session 5 | **[Proposed — to confirm]** Prepare a recording that contains two expenses. Compare the expected transcript, item count, and combined amount with the final records. | To confirm | To confirm | Suggested sources — [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) · [DynamoDB key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |

### Week 20 Achievements:

* **[Proposed — to confirm]** I can trace a recording from the `voices/` prefix to a Transcribe job and connect the completed job to its transcript.
* **[Proposed — to confirm]** I can describe how to compare a transcript with the original recording and check whether it produces the right number of expense records.
