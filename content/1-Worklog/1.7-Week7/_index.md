---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Trace database connectivity and recovery options.
* Compare the setup for a small WordPress site on Lightsail with an EC2 and RDS deployment.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I compared installing a database on EC2 with using RDS. I listed the decisions left to the application owner, from engine choice to backup retention. | 10/08/2026 | 10/08/2026 | [RDS](https://000005.awsfcaj.com/vi/1-introduce/) · [RDS backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html) |
| Tuesday | I matched the subnets in a DB subnet group to the VPC selected when creating an RDS instance. | 11/08/2026 | 11/08/2026 | [DB subnet group](https://000005.awsfcaj.com/vi/2-prerequiste/2.3-create-rds-subnet-group/) · [Create RDS](https://000005.awsfcaj.com/vi/3-create-rds/) |
| Wednesday | I reviewed how the EC2 application uses the endpoint. I picked a first diagnostic step for a timeout and another for a rejected password. | 12/08/2026 | 12/08/2026 | [EC2 & RDS](https://000005.awsfcaj.com/vi/5-deploy-app/) · [DB instance](https://000005.awsfcaj.com/vi/3-create-rds/) |
| Thursday | I compared restoring to a point before an accidental deletion with failing over after an outage. I reviewed when to retain a final lab snapshot. | 13/08/2026 | 13/08/2026 | [Backup & restore](https://000005.awsfcaj.com/vi/6-backup/) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [RDS cleanup](https://000005.awsfcaj.com/vi/7-cleanup/) |
| Friday | I reviewed instance selection and static IP attachment for WordPress on Lightsail and compared the setup steps with EC2 and RDS. | 14/08/2026 | 14/08/2026 | [Lightsail WordPress](https://000045.awsfcaj.com/vi/2-wordpress-instance/2.1-deploy-instance/) · [Static IP](https://000045.awsfcaj.com/vi/2-wordpress-instance/2.2-static-ip/) |

### Achievements in Week 7:

* For RDS connection failures, I check the endpoint, port and security group. A password rejection points me to the login details.
* I can distinguish Multi-AZ failover from recovering deleted data. For a small Lightsail site, I can assess instance sizing and the need for a stable IP address.
