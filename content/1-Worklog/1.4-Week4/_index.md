---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* **[Proposed — to confirm]** IAM roles, CloudWatch, and notifications. I wanted to see how an application gets AWS permissions and how an EC2 metric can become a notification I can act on.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Review an EC2 instance profile and its IAM role. Try an allowed read operation against a lab resource and record which role performed it. | To confirm | To confirm | Suggested sources — [Cloud Journey: IAM roles](https://000048.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Open `CPUUtilization` for the practice instance and compare two chart periods. Check that the graph is scoped to the intended instance. | To confirm | To confirm | Suggested sources — [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |
| Session 3 | **[Proposed — to confirm]** Draft an alarm for the CPU metric. Check how the threshold, evaluation periods, and missing data settings affect its state. | To confirm | To confirm | Suggested sources — [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Set up a practice SNS email subscription for the alarm. Check subscription confirmation separately from whether a test message arrives. | To confirm | To confirm | Suggested sources — [SNS email subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Read the alarm history alongside the metric graph. Look for the time the state changed and the action CloudWatch recorded. | To confirm | To confirm | Suggested sources — [Cloud Journey: CloudWatch](https://000008.awsfcaj.com/) |

### Week 4 Achievements:

* **[Proposed — to confirm]** I can explain how an application on EC2 gets temporary credentials from the IAM role associated through its instance profile. I know to check the role’s policy when the application is denied access.
* **[Proposed — to confirm]** I can read the `CPUUtilization` graph for an EC2 instance and explain how CloudWatch uses the threshold, evaluation periods, and missing-data setting to decide whether the alarm enters the `ALARM` state.
* **[Proposed — to confirm]** When following an alert, I know to check whether the SNS subscription was confirmed, whether CloudWatch recorded the alarm action, and whether the email arrived.
