---
title : "Cost and architecture review"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---

# What drives the monthly cost?

The [project estimate](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/docs/cost.md) for Singapore in November 2026 totals about **USD 13.05 per month** before tax. This models monthly usage. A single lab run depends on request counts and how long resources remain active.

| Service and assumption | USD/month |
|---|---:|
| Textract · 1,000 pages | 10.00000 |
| Transcribe · 125 minutes | 0.75000 |
| API Gateway | 0.10625 |
| Cognito | 0.00000 |
| Lambda | 0.21934 |
| Bedrock | 0.74358 |
| S3 | 0.04870 |
| DynamoDB | 0.03135 |
| CloudWatch | 0.85000 |
| EventBridge, SNS, outbound transfer | 0.00000 |
| Amplify Hosting · 2 GB | 0.30000 |

The first five rows contribute about USD 11.08, additional services USD 1.67 and hosting USD 0.30. Zero values depend on remaining allowances. Initial index creation and PITR are excluded. Update rates and volumes in [AWS Pricing Calculator](https://calculator.aws/) before starting. Afterwards, group Cost Explorer by service and day, allowing for reporting delays.

<!-- S25 Cost Explorer -->

#### Six AWS Well-Architected pillars

| Pillar | Current choice | Limitation and next check |
|---|---|---|
| Operational excellence | SAM reproduces infrastructure with 14-day logs. | One function has an alarm. Consider API 5XX and stalled-job monitoring. |
| Security | JWTs, sub-scoped records, expiring POST forms and private S3. | Test isolation across two users and review Bedrock Region policies. |
| Reliability | Job state and version checks guard writes. | SNS may fail after persistence. Test delivery recovery and rehearse restores before promising recovery times. |
| Performance efficiency | Direct uploads, asynchronous audio and keyed queries. | Repeat measurements by file size and check throttling and pagination. |
| Cost optimization | Daily AI quota and on-demand DynamoDB. | Textract dominates the estimate. Prefer text for simple purchases. |
| Sustainability | Image resizing, recording limits and object expiry. | Measure transferred bytes and retries before claiming savings. |

#### References

[AWS Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [Textract – Pricing](https://aws.amazon.com/textract/pricing/) · [Bedrock – Pricing](https://aws.amazon.com/bedrock/pricing/)

---

[Workshop](../../) · Next → [Clean up resources](../../5.6-resource-cleanup/)
