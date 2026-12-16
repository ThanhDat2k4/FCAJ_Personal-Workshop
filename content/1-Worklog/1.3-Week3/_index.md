---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* **[Proposed — to confirm]** VPC networking and Amazon EC2. I wanted to follow the network path to an EC2 instance and understand how subnet routing and security groups affect connectivity.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Sketch a practice VPC with public and private subnets and record their CIDR ranges. Check for overlapping ranges. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Look at the public subnet’s route table and trace its route through the internet gateway. Check which route table is associated with each subnet. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |
| Session 3 | **[Proposed — to confirm]** Review AMI, instance type, and storage choices before launching a practice EC2 instance. Use the EC2 status checks to see whether it is ready. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon EC2](https://000004.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Check how a security group affects access to the instance. Record the source allowed by the inbound rule and the result of connecting from that source. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon EC2](https://000004.awsfcaj.com/) · [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Review the order for removing the instance and network resources. Look for any lab volume or public IP allocation still listed afterward. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon EC2](https://000004.awsfcaj.com/) · [Cloud Journey: Amazon VPC](https://000003.awsfcaj.com/) |

### Week 3 Achievements:

* **[Proposed — to confirm]** I can explain how a route through an internet gateway makes a subnet public and why an EC2 instance in it still needs an inbound security group rule that allows the right port and source.
* **[Proposed — to confirm]** If a direct connection to EC2 from the internet fails, I know how to narrow it down. I’d review the EC2 status checks, then verify the instance’s public address, the subnet’s route to the internet gateway, and the inbound rule.
