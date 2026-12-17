---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* **[Proposed — to confirm]** Trace a browser request to an application server.
* Interpret application health check settings.
* Compare manual and automatic changes in capacity.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Sketch the FCAJ Management architecture. Locate the Application Load Balancer and its EC2 instances across Availability Zones. | 03/08/2026 | 03/08/2026 | [FCAJ Management](https://000006.awsfcaj.com/vi/1-introduction/) · [ALB](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.2-create-load-balancer/) |
| Tuesday | Review the launch template fields. Identify the settings needed for a new instance to run the same application version as the original. | 04/08/2026 | 04/08/2026 | [Launch template](https://000006.awsfcaj.com/vi/3-create-launch-template/) |
| Wednesday | Follow a listener rule to its target group. Compare the public listener port with the port used by the application. | 05/08/2026 | 05/08/2026 | [Target group](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.1-create-target-group/) · [ALB](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.2-create-load-balancer/) |
| Thursday | Review the health check path, expected response codes and thresholds. Consider a running instance whose health endpoint returns 404. | 06/08/2026 | 06/08/2026 | [Health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) · [Target group](https://000006.awsfcaj.com/vi/4-setup-load-balancer/4.1-create-target-group/) |
| Friday | Model a group with a minimum of one, a desired capacity of two and a maximum of four. Trace the scaling policy as load rises and falls, then review cleanup order. | 07/08/2026 | 07/08/2026 | [Auto Scaling group](https://000006.awsfcaj.com/vi/6-create-auto-scaling-group/) · [Dynamic scaling](https://000006.awsfcaj.com/vi/7-test-solutions/7.3-test-dynamic-scaling-solution/) · [Cleanup](https://000006.awsfcaj.com/vi/8-cleanup/) |

### Week 6 Achievements:

* **[Proposed — to confirm]** I can distinguish the ALB’s routing decision for each request from the Auto Scaling group’s decision about how many instances to run.
* For a persistently unhealthy target, I’d check the path and expected HTTP response before considering extra capacity.
* In my example the group stops at four instances even if demand stays high. I’d then revisit the upper limit and each instance’s capacity.
