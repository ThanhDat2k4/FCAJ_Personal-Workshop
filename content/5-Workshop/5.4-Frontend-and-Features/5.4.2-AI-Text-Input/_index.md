---
title : "Lab 8 · Text input"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.4.2 </b> "
---

# Review before saving · 7 min

1. With account A from Lab 7, open Network and enter **“Ăn sáng 12 nghìn, gửi xe 8 nghìn”**. Look for `POST /expenses/text`, status 201 and the returned job. The `Idempotency-Key` identifies this submission. A completed request with the same key returns its existing job.
2. Check the date, categories and amounts of 12,000 and 8,000 VND. Find the `JOB#` item in `PREVIEW` in DynamoDB. Discard this first draft. `POST /jobs/{jobId}/discard` should leave the job `DISCARDED` and total expenses at zero.
3. Start a fresh entry, correct the draft as needed and confirm once. Check for 201 from `POST /jobs/{jobId}/confirm`, exactly two expenses, 20,000 VND spent and a net 100,000 VND. Reload to verify.
4. On 409, read the job again before taking action. For 429 check the daily allowance of 30 AI jobs per user. There is no need to exhaust it.

<!-- S12 text preview | S13 confirmed expenses -->

#### References

[Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)

---

[Workshop](../../) · Next → [Labs 9–10 · Receipts and voice](../../5.4-frontend-and-features/5.4.3-receipt-and-voice/)
