---
title: "Week 15 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.15. </b> "
---

### Week 15 Objectives:

* Keep lab settings separate from the live environment.
* Read how SAM defines resources and function permissions.
* Design keys for monthly queries by user.

### Tasks to be carried out this week:

**[Proposed — to confirm]** Event dates are confirmed. Project tasks are provisionally assigned to the other dates.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Check Python, Node.js and library requirements. Separate the backend’s Python environment from the frontend installation with npm ci. | 05/10/2026 | 05/10/2026 | [AWS SAM – Prerequisites](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/prerequisites.html) · [Python – venv](https://docs.python.org/3.12/library/venv.html) · [npm ci](https://docs.npmjs.com/cli/v10/commands/npm-ci/) |
| Tuesday | Check how to select an AWS CLI profile and set the Region in SAM. Verify the caller identity, Singapore Region and stack name before reviewing a change set. | 06/10/2026 | 06/10/2026 | [SAM CLI – Configuration](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html) · [AWS CLI – Caller identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [CloudFormation – Change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |
| Wednesday | Sketch PROFILE, EXPENSE and INCOME items for one user. Work out the sort key range for a single month of expenses on paper. | 07/10/2026 | 07/10/2026 | [DynamoDB – Sort keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-sort-keys.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Thursday | I attended AWS for Software & Financial Services Companies Day at Sheraton Saigon Grand Opera and joined Workshop B on building and deploying AI agents on Amazon Bedrock AgentCore with Kiro. | 08/10/2026 | 08/10/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) |
| Friday | Review table TTL and write conditions. Compare the reporting function’s query permissions with the transaction handler’s update permissions. | 09/10/2026 | 09/10/2026 | [DynamoDB – TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) · [DynamoDB – Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) · [Lambda – Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |

### Achievements in Week 15:

* In the single-table design, I use `USER#<sub>` to group records by owner. The EXPENSE prefix and ISO date narrow the query to the period I need.
* I can distinguish asynchronous TTL cleanup from a write condition evaluated during an update.
* Workshop B helped me distinguish deploying an agent on AgentCore from calling a model through Bedrock Converse in FinMate AI.
