---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* **[Proposed — to confirm]** Identify which database tasks AWS manages and which remain with the user.
* Trace the path from a web server to a private database.
* Choose a response to infrastructure failures and data errors.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Compare installing a database on EC2 with using RDS. List the decisions left to the application owner, from engine choice to backup retention. | 10/08/2026 | 10/08/2026 | [RDS](https://000005.awsfcaj.com/vi/1-introduce/) · [RDS backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) |
| Tuesday | Read the lab network diagram and identify the subnets in the DB subnet group. Map out which Availability Zones RDS can use. | 11/08/2026 | 11/08/2026 | [DB subnet group](https://000005.awsfcaj.com/vi/2-prerequiste/2.3-create-rds-subnet-group/) |
| Wednesday | Walk through DB instance settings. Distinguish the database name, endpoint and port needed by the application. | 12/08/2026 | 12/08/2026 | [DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) |
| Thursday | Review how the EC2 application uses the endpoint. Pick a first diagnostic step for a timeout and another for a rejected password. | 13/08/2026 | 13/08/2026 | [EC2 & RDS](https://000005.awsfcaj.com/vi/5-deploy-app/) · [DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) |
| Friday | Compare restoring to a point before an accidental deletion with failing over after an outage. Review when to retain a final lab snapshot. | 14/08/2026 | 14/08/2026 | [Backup & restore](https://000005.awsfcaj.com/vi/6-backup/) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [RDS cleanup](https://000005.awsfcaj.com/vi/7-cleanup/) |

### Week 7 Achievements:

* **[Proposed — to confirm]** I can explain how an EC2 application can reach RDS privately without exposing the database port to the Internet.
* For a timeout, I’d check the endpoint, port and security groups. A password rejection tells me to look at credentials instead.
* I’d use Multi-AZ for instance failure. After an accidental deletion, I’d look for a recovery point just before the change.
