---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Trace how to launch and connect to a Linux instance in a VPC.
* Explore EBS data protection and the permissions an application needs to read S3.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I reviewed the Amazon Linux example. I separated what comes from the AMI from the vCPU count and memory set by the instance type. | 27/07/2026 | 27/07/2026 | [EC2](https://000004.awsfcaj.com/vi/1-introduce/) · [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| Tuesday | I followed the subnet, key pair and security group choices. I listed the connection details needed to start an SSH session from a laptop. | 28/07/2026 | 28/07/2026 | [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) · [SSH](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Wednesday | I compared the running state with EC2 status checks and reviewed which EBS volumes persist when an instance stops for a configuration change. | 29/07/2026 | 29/07/2026 | [EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) · [Stop and start](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html) · [EC2 configuration](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.1-changeconfigureec2/) |
| Thursday | I traced how a snapshot of a volume can become a new volume. I listed the disks and backups worth checking at the end of a lab. | 30/07/2026 | 30/07/2026 | [EBS snapshots](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.2-createec2snapshot/) · [Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) |
| Friday | I traced how an EC2 application reads an S3 file, from attaching a role to identifying the permission required for that object. | 31/07/2026 | 31/07/2026 | [IAM role for EC2](https://000048.awsfcaj.com/vi/3-iamroleec2/3.2-useiamrole/) |

### Achievements in Week 5:

* I can distinguish an SSH timeout from a rejected key. For a timeout, I first check the route and allowed sources on port 22.
* I can use a new volume to inspect data restored from a snapshot. EBS storage can still incur charges while the instance is stopped.
* I can explain how an application obtains temporary credentials from its instance role without storing long-lived keys.
