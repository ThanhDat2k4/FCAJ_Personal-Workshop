---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* **[Proposed — to confirm]** Plan subnets with non-overlapping address ranges.
* Read a route table against a destination address.
* Locate possible connectivity issues on the path to EC2.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Split a sample 10.0.0.0/16 VPC into 10.0.1.0/24 and 10.0.2.0/24. Place each subnet in an Availability Zone on a sketch. | 20/07/2026 | 20/07/2026 | [Subnets](https://000003.awsfcaj.com/vi/1-introduce/1.1-subnets/) · [VPC Resource Map](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.3-vpc-resource-map/) |
| Tuesday | Compare the local route with 0.0.0.0/0. Trace packets to another instance in the VPC and to a public Internet address. | 21/07/2026 | 21/07/2026 | [Route tables](https://000003.awsfcaj.com/vi/1-introduce/1.2-routetable/) · [Internet gateway](https://000003.awsfcaj.com/vi/1-introduce/1.3-internetgateway/) |
| Wednesday | Place an application server in a private subnet. Trace how it could download updates through a public NAT gateway without its own public IPv4 address. | 22/07/2026 | 22/07/2026 | [NAT gateway](https://000003.awsfcaj.com/vi/1-introduce/1.4-natgateway/) · [Internet gateway](https://000003.awsfcaj.com/vi/1-introduce/1.3-internetgateway/) |
| Thursday | Compare inbound and outbound security group rules with network ACL rules. Use an HTTPS connection to trace the return traffic through both layers. | 23/07/2026 | 23/07/2026 | [Security groups](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.1-securitygroup/) · [Network ACLs](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.2-networkacls/) |
| Friday | Revisit last week’s SSH timeout example. Look for a missing route on the resource map and review what Reachability Analyzer can check. | 24/07/2026 | 24/07/2026 | [VPC Resource Map](https://000003.awsfcaj.com/vi/2-firewallinvpc/2.3-vpc-resource-map/) · [Reachability Analyzer](https://000003.awsfcaj.com/vi/4-createec2server/4.4-createreachabilityanalyzer/) |

### Week 4 Achievements:

* **[Proposed — to confirm]** I look at the associated route table to establish Internet connectivity. A subnet’s name can be misleading.
* For direct inbound IPv4 access from the Internet, I also check the instance’s public address and whether the rules allow my source.
* I can account for return traffic automatically allowed by a stateful security group and check both directions separately for a stateless network ACL.
