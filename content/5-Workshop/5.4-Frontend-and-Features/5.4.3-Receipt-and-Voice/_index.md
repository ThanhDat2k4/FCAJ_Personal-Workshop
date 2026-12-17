---
title : "Labs 9–10 · Receipts and voice"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.4.3 </b> "
---

# Trace a file from S3 to a draft

#### Lab 9 · 7 min · Read a receipt

1. Keep session A from Lab 8. Prepare a fictional receipt dated today with a total of 40,000 VND. Choose a JPEG up to 5 MiB. The PWA limits the long edge to 2,000 pixels and produces a JPEG.
2. Open Network. `POST /upload-url` issues a form valid for 300 seconds. The browser posts the signed fields and file directly to S3. Record when it returns 204. This confirms the upload.
3. In S3 → Objects find `receipts/<sub>/<jobId>.jpg`. Inspect ReceiptFunction logs. Textract AnalyzeExpense extracts summary fields and line items, then Bedrock normalizes them. Compare the draft with the receipt to spot double-counting of totals and items. Discard the draft to preserve Lab 8 totals.
4. If no draft appears, inspect the job and the `receipts/` event notification before uploading again.

<!-- S14 S3 receipt | S15 receipt draft -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-event-notifications.png"><img src="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-event-notifications.png" alt="S3 routes uploads under voices/ and receipts/ to separate Lambda functions." width="1000" loading="lazy"></a>
  <figcaption><em>S3 routes uploads under voices/ and receipts/ to separate Lambda functions.</em></figcaption>
</figure>

#### Lab 10 · 8 min · Record a Vietnamese sentence

1. After checking the upload path in Lab 9, grant microphone access on localhost or HTTPS. Speak the Lab 8 sentence and stop within 60 seconds. Use WebM or MP4 up to 10 MiB.
2. Follow the S3 `voices/<sub>/` event through StartVoiceFunction to Transcribe → Transcription jobs. Find `fm__<jobId>` with language `vi-VN`. On completion check `transcripts/<jobId>.json`.
3. Match the EventBridge `COMPLETED` or `FAILED` rule to the logs of TranscriptFunction or TranscribeFailedFunction respectively. The job page polls `GET /jobs/{jobId}` about every two seconds for 60 seconds. If polling ends, recheck the existing job.
4. Measure from the S3 204 to the first PREVIEW. Compare the amounts with the spoken sentence and discard the draft. Images and audio have a 180-day lifecycle and transcripts seven days. Discarding a draft does not guarantee immediate file deletion.

<!-- S16 Transcribe job | S17 EventBridge rules | S18 voice draft -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-lifecycle.png"><img src="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/s3-lifecycle.png" alt="All three S3 object expiration rules are enabled." width="1000" loading="lazy"></a>
  <figcaption><em>All three S3 object expiration rules are enabled.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-jobs.png"><img src="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-jobs.png" alt="Amazon Transcribe shows completed Vietnamese transcription jobs." width="1000" loading="lazy"></a>
  <figcaption><em>Amazon Transcribe shows completed Vietnamese transcription jobs.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-rules.png"><img src="../../../images/5-Workshop/5.4.3-Receipt-and-Voice/transcribe-rules.png" alt="The two EventBridge rules handle completed and failed transcription jobs." width="1000" loading="lazy"></a>
  <figcaption><em>The two EventBridge rules handle completed and failed transcription jobs.</em></figcaption>
</figure>

#### References

[S3 – Presigned POST](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) · [Textract – AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html) · [Transcribe – Start job](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) · [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html)

---

[Workshop](../../) · Next → [Lab 11 · Reports and alerts](../../5.4-frontend-and-features/5.4.4-reports-and-alerts/)
