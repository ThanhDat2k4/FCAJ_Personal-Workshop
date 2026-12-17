---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Compare metrics and logs to investigate a slow application.
* Trace an alert and distinguish the two directions of DNS queries between a VPC and an on-premises network.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I located EC2 CPUUtilization by InstanceId. I compared the average and maximum over the same period to spot short spikes. | 24/08/2026 | 24/08/2026 | [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| Tuesday | I read a Logs Insights query. I narrowed the window around an error and sort the records to see what happened just before it. | 25/08/2026 | 25/08/2026 | [Logs Insights](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.2-logs-insights/) |
| Wednesday | I studied the application error count alarm. I adapted it on paper to average CPU above 80% for two consecutive periods and identify the transition point. | 26/08/2026 | 26/08/2026 | [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) · [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| Thursday | I followed the SNS email subscription and confirmation steps. I distinguished the confirmation message from a notification sent on an alarm transition. | 27/08/2026 | 27/08/2026 | [SNS subscriptions](https://000077.awsfcaj.com/vi/3-simplesubpub/3.1-subscribe/) · [SNS email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| Friday | I sketched two DNS queries, one from the office network into the VPC and one in the opposite direction. For each, I identified the Route 53 Resolver endpoint involved. | 28/08/2026 | 28/08/2026 | [Inbound endpoint](https://000010.awsfcaj.com/vi/5-setuphyriddns/5.3-createie/) · [Outbound endpoint](https://000010.awsfcaj.com/vi/5-setuphyriddns/5.1-createoe/) |

### Achievements in Week 9:

* When CPU usage spikes, I can match the instance and time window to its logs. A single spike may leave the alarm unchanged, depending on how many periods must breach the threshold.
* I can tell an SNS subscription confirmation apart from an alert. To check delivery, I would review both the alarm history and the inbox.
* I would use an inbound endpoint for queries from the office into the VPC and an outbound endpoint to forward queries back to the office.
