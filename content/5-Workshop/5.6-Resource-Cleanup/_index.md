---
title : "Clean up resources"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

# Retire the lab environment

Use only the disposable stack you created. Stack deletion can remove data, users and log history. Save sanitized evidence before continuing.

1. Stop Vite and uploads. Verify the account, Region, stack and BucketName again. Stop if any resource is shared or unfamiliar.

~~~powershell
aws sts get-caller-identity
aws cloudformation describe-stacks --stack-name finmate-lab --region ap-southeast-1 --query "Stacks[0].[StackId,Outputs]"
aws cloudformation list-stack-resources --stack-name finmate-lab --region ap-southeast-1 --output table
~~~

2. If you completed Lab 6, open the lab app in Amplify → App settings and delete only that test app. Wait for active jobs to finish. In Transcribe delete only job records whose IDs match your tests.
3. Open S3 → the bucket matching the output → Empty. Check versions and delete markers if versioning was ever enabled. Verify the bucket is empty. Leave shared SAM deployment buckets alone.
4. In the project directory run the interactive command below. Read the stack name and proposed artifact removals before confirming.

~~~powershell
sam delete --stack-name finmate-lab --region ap-southeast-1
~~~

5. In CloudFormation filter for Deleted and verify `DELETE_COMPLETE`. On `DELETE_FAILED` inspect Events, resolve the specific dependency and retry. Compare the inventory with S3, DynamoDB, Cognito, Lambda, API Gateway, Scheduler, EventBridge, SNS and CloudWatch. Check for residual logs, alarms, subscriptions and artifacts, then review costs once Billing updates.

<!-- S26 CloudFormation DELETE_COMPLETE -->

#### References

[S3 – Empty bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) · [SAM delete](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-delete.html) · [CloudFormation – Delete stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)

---

[Workshop](../)
