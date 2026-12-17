---
title : "Prerequisites"
date : 2024-01-01 
weight : 2 
chapter : false
pre : " <b> 5.2. </b> "
---

# Prepare your account and tools

- Use a dedicated AWS lab account, MFA and a profile with temporary credentials. Avoid root. Select Singapore (`ap-southeast-1`). Set an AWS Budgets email threshold based on [Cost and architecture review](../5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/). Alerts can lag and do not cap spending.
- In Bedrock, check access and quotas for `apac.amazon.nova-lite-v1:0`. Organization policies must allow invocation in the profile’s destination Regions. Inference may run outside Singapore. Use synthetic data.
- Have two test mailboxes, a current browser, a sample receipt and a microphone if recording. On Windows use PowerShell, Git, Python 3.12, Node.js 22.12 or later, npm, AWS CLI v2, SAM CLI and an editor such as VS Code.

#### Permissions

The deployer needs to create and inspect CloudFormation change sets, upload artifacts to S3, create and pass service roles, manage the template resources and read CloudWatch. Scope `iam:PassRole` to lab roles. Amplify permissions are only needed in Lab 6.

Compare each function’s `Policies` in the [SAM template](https://github.com/ThanhDat2k4/FinMate-AI/blob/898c4992dcc9c229317dab3170e601c0ff484d0f/template.yaml). ReceiptFunction reads images and calls AnalyzeExpense, while TextExpenseFunction needs InvokeModel. Keep AWS credentials out of browsers and Git.

#### References

[Lambda – Execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) · [Bedrock – Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) · [SAM CLI – Configuration](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html)

---

[Workshop](../) · Next → [Local setup](../5.3-backend-deployment/)
