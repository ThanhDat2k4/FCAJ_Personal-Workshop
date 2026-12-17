---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* **[Proposed — to confirm]** Choose a metric that reflects the problem being investigated.
* Trace an alarm from CloudWatch to an SNS subscriber.
* Distinguish event matching, notification delivery and queueing.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Locate EC2 CPUUtilization by InstanceId. Compare the average and maximum over the same period to spot short spikes. | 07/09/2026 | 07/09/2026 | [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| Tuesday | Read a Logs Insights query. Narrow the window around an error and sort the records to see what happened just before it. | 08/09/2026 | 08/09/2026 | [Logs Insights](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.2-logs-insights/) |
| Wednesday | Study the application error count alarm. Adapt it on paper to average CPU above 80% for two consecutive periods and identify the transition point. | 09/09/2026 | 09/09/2026 | [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) · [Metrics](https://000008.awsfcaj.com/vi/3-cloud-watch-metric/3.1-view-metrics/) |
| Thursday | Follow the SNS email subscription and confirmation steps. Distinguish the confirmation message from a notification sent on an alarm transition. | 10/09/2026 | 10/09/2026 | [SNS subscriptions](https://000077.awsfcaj.com/vi/3-simplesubpub/3.1-subscribe/) · [SNS email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| Friday | Read an EventBridge pattern using source and detail-type. Compare event selection with the example of SNS delivering one order to multiple SQS queues. | 11/09/2026 | 11/09/2026 | [EventBridge patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) · [SNS fan-out](https://000077.awsfcaj.com/vi/3-simplesubpub/3.2-order-fanout/) |

### Week 11 Achievements:

* **[Proposed — to confirm]** I’d use the graph to narrow down the unusual period before opening the logs, reducing the number of entries to inspect.
* Under my two-period rule, one CPU spike would be insufficient if the next period’s average fell below the threshold.
* I can check alarm state, SNS subscription state and actual email delivery separately. Confirming the subscription establishes that the address is subscribed.
* I can use EventBridge to match events, SNS to distribute messages and SQS to let each consumer work at its own pace.
