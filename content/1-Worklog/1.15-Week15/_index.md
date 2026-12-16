---
title: "Week 15 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.15. </b> "
---

### Week 15 Objectives:

* **[Proposed — to confirm]** I wanted to turn the architecture into an infrastructure template that a workshop reader could inspect and validate.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Map Lambda, API Gateway, the media bucket, and DynamoDB to declarations in the template. Check cross-resource references. | To confirm | To confirm | Suggested sources — FinMate AI specification, v4 · [CloudFormation template anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html) |
| Session 2 | **[Proposed — to confirm]** List the services each handler needs to call. Draft a permissions table with the actions and target resources for each role. | To confirm | To confirm | Suggested sources — [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · FinMate AI specification, v4 |
| Session 3 | **[Proposed — to confirm]** Draft a validation step for the SAM template and record which file and messages a participant should check. | To confirm | To confirm | Suggested sources — [SAM template validation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) |
| Session 4 | **[Proposed — to confirm]** Outline a guided stack deployment. Identify where to check stack events if creation fails and which outputs to record if it succeeds. | To confirm | To confirm | Suggested sources — [Deploying with SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · [CloudFormation template anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html) |
| Session 5 | **[Proposed — to confirm]** Match the API endpoint, Cognito identifiers, and media bucket output to the workshop steps that consume them. | To confirm | To confirm | Suggested sources — [Deploying with SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · FinMate AI specification, v4 |

### Week 15 Achievements:

* **[Proposed — to confirm]** I can map an AWS resource in the design to its SAM or CloudFormation declaration and identify which outputs are needed later.
* **[Proposed — to confirm]** I can review a Lambda role against the actions and resources its handler needs and describe where to check stack status during deployment.
