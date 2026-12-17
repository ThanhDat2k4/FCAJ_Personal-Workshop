---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Choose an identity for routine work and interpret policies for individual requests.
* Distinguish group permissions from temporary role sessions.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I compared the root user with an everyday identity. I walked through the extra verification step that MFA adds to sign-in. | 13/07/2026 | 13/07/2026 | [Root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) · [MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |
| Tuesday | I sketched how users, groups and policies fit together in the IAM example. I considered which permissions to review when someone leaves a group. | 14/07/2026 | 14/07/2026 | [IAM users & groups](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) · [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| Wednesday | I read the Effect, Action and Resource fields. I used an S3 file to distinguish listing a bucket from reading an object. | 15/07/2026 | 15/07/2026 | [IAM policy](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) |
| Thursday | I followed the role-switching example. I compared the role’s trust policy with the permissions it grants once assumed. | 16/07/2026 | 16/07/2026 | [IAM role](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) · [Switch role](https://000002.awsfcaj.com/vi/4-switch-roles/4.3-switchrole/) |
| Friday | I worked through why someone might be able to read a file but not edit it, tracing the group, policies and active role involved in each request. | 17/07/2026 | 17/07/2026 | [IAM users and groups](https://000002.awsfcaj.com/vi/1-introduction/1.1-group-user/) · [IAM policies](https://000002.awsfcaj.com/vi/1-introduction/1.2-iam-policy/) · [IAM roles](https://000002.awsfcaj.com/vi/1-introduction/1.3-iam-role/) |

### Achievements in Week 3:

* I can identify tasks that require root and explain why MFA matters. For routine work, I choose an identity with only the necessary access.
* When I see AccessDenied, I check the active identity, action and resource before requesting more permissions.
