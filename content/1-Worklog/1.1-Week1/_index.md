---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* **[Proposed — to confirm]** AWS account, cost tracking, and IAM. I wanted a practice environment where I could identify the account in use, keep an eye on spending, and explain who had access to what.
* My initial draft mentions AWS Free Tier, AWS Budgets, and IAM. I kept these topics so I can check when I practiced them and which settings I used.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Review account setup and the difference between the root user and a day-to-day identity. Look for the account setup checklist. | To confirm | To confirm | Suggested sources — [Cloud Journey: AWS account](https://000001.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Set a small practice budget and review the email alert threshold. Check the saved threshold and recipient in AWS Budgets. | To confirm | To confirm | Suggested sources — [Cloud Journey: AWS Budgets](https://000007.awsfcaj.com/) |
| Session 3 | **[Proposed — to confirm]** Trace how a policy reaches an IAM user through a group. Use one allowed action and one denied action to check the difference. | To confirm | To confirm | Suggested sources — [Cloud Journey: IAM](https://000002.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Compare a role assumed by an application with permissions attached to a user. Check the role’s trusted principal and allowed actions. | To confirm | To confirm | Suggested sources — [Cloud Journey: IAM roles](https://000048.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Review the AWS CLI profile and default Region. Look for a redacted `aws sts get-caller-identity` result to identify the profile in use. | To confirm | To confirm | Suggested sources — [Cloud Journey: AWS CLI](https://000011.awsfcaj.com/) |

### Week 1 Achievements:

* **[Proposed — to confirm]** I can distinguish the AWS account root user from the identity I use day to day. I know how to use `aws sts get-caller-identity` to check which identity the CLI is using.
* **[Proposed — to confirm]** I can trace a permission from an IAM policy attached to a group down to a user in that group, then check whether the policy applies to the action and resource in question.
* **[Proposed — to confirm]** I can explain how an AWS Budgets threshold triggers a cost alert and why the alert is a signal to check spending. Spending can continue after the alert.
