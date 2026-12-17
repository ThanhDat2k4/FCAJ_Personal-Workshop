---
title : "Lab 4 · Inspect resources"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

# Match the stack to the diagram · 7 min

1. After Lab 3, read the outputs and count functions by stack. The template names the stage `prod` even in a lab.

~~~powershell
$stack = "finmate-lab"
$o = (aws cloudformation describe-stacks --stack-name $stack --output json | ConvertFrom-Json).Stacks[0].Outputs
$o | Format-Table OutputKey,OutputValue
aws cloudformation list-stack-resources --stack-name $stack --query "length(StackResourceSummaries[?ResourceType=='AWS::Lambda::Function'])" --output json
~~~

2. In CloudFormation → Resources follow each physical ID and check the following.

| Console | What to look for |
|---|---|
| Lambda | 15 stack functions, matching the logical IDs in [Architecture and data flow](../../5.1-architecture/) |
| API Gateway → Resources, Stages | 26 operations excluding OPTIONS, prod stage, Cognito on /me |
| Cognito | User pool and app client match Outputs |
| DynamoDB → Indexes | Table and both indexes GSI1 and GSI2 are ACTIVE |
| S3 → Permissions, Properties, Management | Public access blocked, SSE-S3, two object creation notifications and three lifecycle rules |
| EventBridge, Scheduler | Two Transcribe rules and two enabled schedules |
| SNS, CloudWatch | Two topics and one alarm for the text function |

3. If counts differ, check Region, stack filters and deployment status before editing anything. Amplify is created separately in Lab 6.

<!-- S03 Outputs | S04 Lambda | S05 API Gateway | S06 Cognito | S07 DynamoDB | S08 S3 -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/dynamodb-indexes.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/dynamodb-indexes.png" alt="Both GSI1 and GSI2 appear as Active under Global secondary indexes." width="1000" loading="lazy"></a>
  <figcaption><em>Both GSI1 and GSI2 appear as Active under Global secondary indexes.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/expense-table.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/expense-table.png" alt="ExpenseTable is the shared DynamoDB table in this stack." width="1000" loading="lazy"></a>
  <figcaption><em>ExpenseTable is the shared DynamoDB table in this stack.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/media-bucket.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/media-bucket.png" alt="MediaBucket stores receipts, audio and transcripts." width="1000" loading="lazy"></a>
  <figcaption><em>MediaBucket stores receipts, audio and transcripts.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/stack-outputs.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/stack-outputs.png" alt="The five stack outputs. I masked their values before sharing this screenshot." width="1000" loading="lazy"></a>
  <figcaption><em>The five stack outputs. I masked their values before sharing this screenshot.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/lambda-functions.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/lambda-functions.png" alt="Filtering the FinMate AI stack by resource type lists all 15 Lambda functions." width="1000" loading="lazy"></a>
  <figcaption><em>Filtering the FinMate AI stack by resource type lists all 15 Lambda functions.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/api-gateway-stage.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/api-gateway-stage.png" alt="The FinMate AI REST API, deployment and prod stage in CloudFormation." width="1000" loading="lazy"></a>
  <figcaption><em>The FinMate AI REST API, deployment and prod stage in CloudFormation.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.2-Resource-Verification/cognito-resources.png"><img src="../../../images/5-Workshop/5.3.2-Resource-Verification/cognito-resources.png" alt="Match the Cognito user pool and app client to the stack outputs." width="1000" loading="lazy"></a>
  <figcaption><em>Match the Cognito user pool and app client to the stack outputs.</em></figcaption>
</figure>

#### References

[CloudFormation – Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [S3 – Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)

---

[Workshop](../../) · Next → [Frontend and demo](../../5.4-frontend-and-features/)
