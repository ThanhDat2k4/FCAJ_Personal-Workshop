---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* **[Proposed — to confirm]** Choose an appropriate identity for everyday tasks.
* Trace a permission from an identity to a specific action and resource.
* Check which identity the CLI uses and how to track lab costs.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Compare the root user with an everyday identity. Walk through the extra verification step that MFA adds to sign-in. | 06/07/2026 | 06/07/2026 | [Root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) · [MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |
| Tuesday | Sketch how users, groups and policies fit together in the IAM example. Consider which permissions to review when someone leaves a group. | 07/07/2026 | 07/07/2026 | [IAM users & groups](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) · [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| Wednesday | Read the Effect, Action and Resource fields. Use an S3 file to distinguish listing a bucket from reading an object. | 08/07/2026 | 08/07/2026 | [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| Thursday | Follow the role-switching example. Compare the role’s trust policy with the permissions it grants once assumed. | 09/07/2026 | 09/07/2026 | [IAM role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) · [Switch role](https://000002.awsfcaj.com/vi/4-switch-roles/4.3-switchrole/) |
| Friday | Review CLI profiles and Regions, then interpret sample output from `aws sts get-caller-identity`. Locate the alert threshold for a lab cost budget. | 10/07/2026 | 10/07/2026 | [AWS CLI](https://000011.awsfcaj.com/vi/3-installcli/) · [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [Cost Budget](https://000007.awsfcaj.com/vi/2-cost-budgets/) |

### Week 2 Achievements:

* **[Proposed — to confirm]** I’d reserve root access for tasks that require it and use an identity with limited permissions for routine work.
* When I see AccessDenied, I can check the caller’s ARN, the requested action and the resource before considering any broader permissions.
* I know a budget alert is a warning. Running resources can still incur charges after the threshold is reached.
