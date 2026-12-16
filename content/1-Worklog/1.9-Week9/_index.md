---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* **[Proposed — to confirm]** I wanted to follow an event from the service that produces it to the target that handles it.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Read the Cloud Journey example and identify the event producer, rule, and target. Sketch where data moves between them. | To confirm | To confirm | Suggested sources — [Cloud Journey — event-driven architecture](https://000054.awsfcaj.com/) · [EventBridge rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) |
| Session 2 | **[Proposed — to confirm]** Break a sample event into its source, detail type, and detail fields. Pick the fields necessary to match one status. | To confirm | To confirm | Suggested sources — [EventBridge event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) |
| Session 3 | **[Proposed — to confirm]** Compare two events from the same producer with different status values. Predict which one the example rule would forward. | To confirm | To confirm | Suggested sources — [EventBridge event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html) · [EventBridge rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) |
| Session 4 | **[Proposed — to confirm]** Identify which target would receive a matching event. Note what log entry would help confirm that the Lambda target received it. | To confirm | To confirm | Suggested sources — [EventBridge rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) · [Lambda logs in CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| Session 5 | **[Proposed — to confirm]** Compare an event-triggered rule with a time-based schedule. Map each to a practical example and its expected trigger. | To confirm | To confirm | Suggested sources — [EventBridge rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) · [EventBridge Scheduler schedule types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) |

### Week 9 Achievements:

* **[Proposed — to confirm]** I can read an event pattern and predict whether examples with different sources, types, or status values will match.
* **[Proposed — to confirm]** I can explain when to use a rule that reacts to an event and when to use a schedule that invokes a target at a chosen time.
