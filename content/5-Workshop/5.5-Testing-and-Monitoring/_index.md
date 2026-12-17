---
title : "Testing and monitoring"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

# Match an action to CloudWatch

#### Trace a request

1. Record the Lab 8 timestamp, time zone, path and HTTP status. In CloudWatch → Logs Insights select `/finmate/finmate-lab` and the test window. Shared logs are retained for 14 days.

~~~text
fields @timestamp, @logStream, @requestId, @duration, @maxMemoryUsed
| filter @type = "REPORT"
| sort @timestamp desc
| limit 30
~~~

2. Select the TextExpenseFunction stream and locate the same Lambda RequestId in START, END and REPORT. Compare Duration and Max Memory Used against the 256 MiB allocation. API Gateway and Lambda request IDs can differ.
3. In Metrics → AWS/Lambda → By Function Name use the same window. Choose Sum for Invocations, Errors and Throttles, and Average and Maximum for Duration. Lab 10 user latency also includes batch processing and the next poll.

<!-- S22 Lambda REPORT | S23 CloudWatch metrics -->

<figure align="center">
  <a href="../../images/5-Workshop/5.5-Testing-and-Monitoring/daily-reminder-metrics.png"><img src="../../images/5-Workshop/5.5-Testing-and-Monitoring/daily-reminder-metrics.png" alt="The Monitor tab for DailyReminderFunction shows invocations, duration and errors over one week." width="1000" loading="lazy"></a>
  <figcaption><em>The Monitor tab for DailyReminderFunction shows invocations, duration and errors over one week.</em></figcaption>
</figure>

#### Alarm coverage

Use CloudFormation to find the physical name of `TextErrorsAlarm` under Alarms. It watches only TextExpenseFunction for an `AWS/Lambda Errors` sum of at least one in a single 300-second period. Missing data is `notBreaching`. Inspect History → Actions and the `SystemAlarmTopic` subscription. A handler returning an HTTP 500 response may leave Errors unchanged.

<!-- S24 alarm history -->

<figure align="center">
  <a href="../../images/5-Workshop/5.5-Testing-and-Monitoring/cloudwatch-alarm.png"><img src="../../images/5-Workshop/5.5-Testing-and-Monitoring/cloudwatch-alarm.png" alt="CloudWatch shows TextErrorsAlarm in the OK state at the time of capture." width="1000" loading="lazy"></a>
  <figcaption><em>CloudWatch shows TextErrorsAlarm in the OK state at the time of capture.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../images/5-Workshop/5.5-Testing-and-Monitoring/alarm-resource.png"><img src="../../images/5-Workshop/5.5-Testing-and-Monitoring/alarm-resource.png" alt="The TextErrorsAlarm stack resource identifies the alarm to inspect in CloudWatch." width="1000" loading="lazy"></a>
  <figcaption><em>The TextErrorsAlarm stack resource identifies the alarm to inspect in CloudWatch.</em></figcaption>
</figure>

#### Recorded project results

These observations come from sections 16 and 20 of the FinMate AI project record. For a new run, record environment, inputs, expected and observed outcomes and time separately.

| Scope | Observation | Limitation |
|---|---|---|
| Local | 76 pytest cases passed in 85.37 seconds. Vite build, SAM lint and build passed at handover. | No model quality measurement. |
| Mocked | Repeat confirmation did not duplicate expenses. A stale PATCH returned 409. Threshold notices were deduplicated. | Mock SNS sent no real email. |
| AWS API | Income 120,000 VND, expenses 30,000 VND, net 90,000 VND. `weeks=13` returned 400. | Separate dataset from Lab 8. |
| S3 → PREVIEW | Sample JPEG yielded 40,000 VND in 6.2 s. Synthetic WebM yielded 12,000 and 8,000 VND in 16.6 s. | Two individual observations cannot establish p95. |
| 7–13 Dec 2026, Vietnam time | Seven daily invocations and one weekly invocation, both with zero Errors. | Delivery counts remain unknown. |
| 30 Nov 2026, 22:34 Vietnam time | Manual SetAlarmState led to a successful action and confirmed email receipt. | Only the notification path was verified. |

Further device checks cover OTP, password recovery, camera, HEIC, noisy microphone input and speech without an amount. Mask email, AWS account IDs, JWTs, OTPs, signing credentials and financial details in evidence.

- [Troubleshooting](../5.5-testing-and-monitoring/5.5.1-troubleshooting/)
- [Cost and architecture review](../5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/)

#### References

[Lambda – Testing](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) · [Lambda – Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) · [CloudWatch – SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html)

---

[Workshop](../) · Next → [Troubleshooting](../5.5-testing-and-monitoring/5.5.1-troubleshooting/)
