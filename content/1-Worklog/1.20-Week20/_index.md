---
title: "Week 20 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.20. </b> "
---

### Week 20 Objectives:

* Trace a recording from the browser to a draft.
* Match transcription results to the correct job.
* Choose precise timing boundaries.

### Tasks to be carried out this week:

**[Proposed — to confirm]** The dates assigned to individual tasks need confirmation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Review how MediaRecorder selects a supported format and stops after 60 seconds. Check the 10 MiB upload limit. | 09/11/2026 | 09/11/2026 | [MDN – MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/isTypeSupported_static) · [S3 – POST policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html) |
| Tuesday | Follow a file under voices/ to StartVoiceFunction. Check how the fm__ job name is formed and vi-VN selected for batch transcription. | 10/11/2026 | 10/11/2026 | [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [Lambda – S3 events](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Wednesday | Review the two EventBridge rules for COMPLETED and FAILED. Match each to its handler and trace source validation before updating the job. | 11/11/2026 | 11/11/2026 | [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html) · [Transcribe – Get job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_GetTranscriptionJob.html) · [EventBridge – Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) |
| Thursday | Trace the JSON path under transcripts/ and the transcript extraction step. Review how a sentence with several amounts becomes a draft. | 12/11/2026 | 12/11/2026 | [Transcribe – Data formats](https://docs.aws.amazon.com/transcribe/latest/dg/how-input.html) · [Bedrock – Converse](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| Friday | Review how the browser schedules each status check. Define the wait for a synthetic WebM sample from S3 acceptance to the API response with PREVIEW. | 13/11/2026 | 13/11/2026 | [MDN – setTimeout](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout) · [Transcribe – Get job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_GetTranscriptionJob.html) |

### Achievements in Week 20:

* I can separate transcription errors from amount extraction errors. Once a transcript exists, I’d check the wording before investigating Bedrock extraction.
* I know a job can keep running after polling stops. Checking the original job can prevent an unnecessary second upload.
* I’d describe the S3-to-draft interval as a combination of several stages. A synthetic WebM sample leaves phone microphone performance in noisy settings open.
