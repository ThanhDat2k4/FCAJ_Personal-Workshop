---
title : "Troubleshooting"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---

# Isolate the failing step

Use these scenarios to diagnose a new run. Check the current state before retrying a write to avoid duplicates.

| Symptom | First check | Fix and verify |
|---|---|---|
| AccessDenied | STS, Region and denied action | Obtain the missing permission and review the change set again. |
| Rollback | CloudFormation Events and bucket conflicts | Fix the first failure. Follow [Clean up resources](../../5.6-resource-cleanup/) only for your failed lab stack. |
| 401 | Expired token or wrong pool | Compare Outputs, sign in again and retry GET /me. |
| CORS | Identify the failing hostname | Compare origin with AppOrigin and OPTIONS. For S3 inspect bucket CORS. |
| 409 | Confirmed job or stale version | Reload the job or expense and compare the latest values before editing. |
| AI_PARSE_ERROR | Amount, date or JSON structure | After up to three parsing attempts, clarify the amount or use manual entry. |
| S3 403 | Expiry, MIME, size and POST fields | Request a fresh form if expired and check 204 and the job. |
| OCR mismatch | Compare total and line items | Use a legible image and correct or discard the draft. |
| Audio delay | Transcribe job and FailureReason | Check the rule, S3 read permission and target logs, then reload the job. |
| Missing email | Distinguish the two SNS topics | Check confirmation, filters, eligibility and spam. |
| Stale interface | Check the bundle version | Verify the build, update the service worker and open a private window. |

#### References

[API Gateway – CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html) · [EventBridge – Transcribe](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-transcribe.html) · [SNS – Message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html)

---

[Workshop](../../) · Next → [Cost and architecture review](../../5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/)
