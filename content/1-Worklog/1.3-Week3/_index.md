---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* **[Proposed — to confirm]** Understand the choices involved in launching a Linux server.
* Identify SSH prerequisites and check instance health.
* Separate the lifecycle of an instance from that of its storage.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Review the Amazon Linux example. Separate what comes from the AMI from the vCPU count and memory set by the instance type. | 13/07/2026 | 13/07/2026 | [EC2](https://000004.awsfcaj.com/vi/1-introduce/) · [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| Tuesday | Follow the subnet, key pair and security group choices. List the connection details needed to start an SSH session from a laptop. | 14/07/2026 | 14/07/2026 | [Amazon Linux](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.1-createlinuxinstance/) · [SSH](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Wednesday | Compare the running state with EC2 status checks. Separate an SSH timeout from a rejected key and identify where to start troubleshooting each one. | 15/07/2026 | 15/07/2026 | [Status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) · [SSH](https://000004.awsfcaj.com/vi/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Thursday | Compare changing the instance type with increasing EBS capacity. Check what happens to data and storage charges when an EBS-backed instance stops. | 16/07/2026 | 16/07/2026 | [Instance type](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.1-changeconfigureec2/) · [EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) · [Stop & start](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html) |
| Friday | Trace how a snapshot of a volume can become a new volume. List the disks and backups worth checking at the end of a lab. | 17/07/2026 | 17/07/2026 | [EBS snapshots](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.2-createec2snapshot/) · [Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) |

### Week 3 Achievements:

* **[Proposed — to confirm]** I can choose an AMI for the operating system and assess CPU and memory separately when sizing the instance.
* For an SSH timeout, I’d check the network path and permitted sources on port 22. If the host responds but rejects the key, I’d check the username and private key.
* I know EBS storage persists and remains billable while the instance is stopped. I can restore a snapshot to a separate volume before replacing the original.
