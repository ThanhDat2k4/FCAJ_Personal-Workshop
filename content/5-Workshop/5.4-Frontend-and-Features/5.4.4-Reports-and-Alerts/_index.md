---
title : "Lab 11 · Reports and alerts"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4.4 </b> "
---

# Check budget thresholds and schedules · 13 min

1. After Lab 10, open the test month. At 20,000 VND spent against a 25,000 VND budget, check for the 80% notice. Add a manual 5,000 VND expense to reach 100%. Reload and check for one notice per threshold in the period.
2. Compare `GET /summary` with `GET /export` for the same month. Open the UTF-8 BOM CSV and check Vietnamese text and all three expenses. Net cash flow is now 95,000 VND, calculated as recorded income less expenses. Python computes totals and forecasts. AI helps explain the weekly report.
3. Inspect `GET /trends/weekly`. The stacked chart defaults to eight weeks and accepts 1–12 complete Monday-to-Sunday weeks. Today’s purchases may not appear yet.
4. Enable reports and reminders in preferences. For email, confirm the SNS subscription and check the `userId` filter on `AlertTopic`. Verify in-app notices and inbox delivery separately.
5. In Scheduler → Schedules check `Asia/Ho_Chi_Minh`. The Sunday 20:00 report can miss later transactions. Daily reminders at 21:00 target eligible users without income or expenses that day. Enable reminders for B and leave its ledger empty as a control.

You can finish before the scheduled run. Record only the configuration until it fires. Then compare logs, notification records and the inbox before drawing conclusions.

<!-- S19 budget and summary | S20 Scheduler | S21 SNS -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.4-Reports-and-Alerts/schedules.png"><img src="../../../images/5-Workshop/5.4.4-Reports-and-Alerts/schedules.png" alt="CloudFormation lists separate schedules for daily reminders and weekly reports." width="1000" loading="lazy"></a>
  <figcaption><em>CloudFormation lists separate schedules for daily reminders and weekly reports.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.4-Reports-and-Alerts/sns-topics.png"><img src="../../../images/5-Workshop/5.4.4-Reports-and-Alerts/sns-topics.png" alt="AlertTopic handles user notifications and SystemAlarmTopic receives operational alarms." width="1000" loading="lazy"></a>
  <figcaption><em>AlertTopic handles user notifications and SystemAlarmTopic receives operational alarms.</em></figcaption>
</figure>

#### References

[Scheduler – Cron](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [SNS – Filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html)

---

[Workshop](../../) · Next → [Testing and monitoring](../../5.5-testing-and-monitoring/)
