---
title : "Lab 3 · Deploy with SAM"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

# Create a lab stack · 10 min

1. After Lab 2, check S3 for `finmate-v5-<accountId>-ap-southeast-1`. If it exists, switch to another lab account. Renaming the stack will not avoid a collision. Leave the existing bucket intact.
2. Verify the account, copy the sample configuration if missing and start an interactive deployment.

~~~powershell
aws sts get-caller-identity
if (!(Test-Path samconfig.toml)) { Copy-Item samconfig.toml.example samconfig.toml }
sam deploy --guided --stack-name finmate-lab --region ap-southeast-1
~~~

3. Set `AppOrigin` to `http://localhost:5175`. Use a test operations mailbox for `AlertEmail` or leave it blank to skip email. Keep `resolve_s3` for SAM artifacts, enable change set confirmation, acknowledge `CAPABILITY_IAM` and keep rollback enabled. Review any public endpoint warnings.
4. Approve only changes to the intended lab. In CloudFormation → Events wait for `CREATE_COMPLETE`. On rollback, find the first actionable `CREATE_FAILED` event. If you supplied an address, confirm the SNS subscription by email.

<!-- S02 CloudFormation Events -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.3.1-SAM-Deployment/stack-status.png"><img src="../../../images/5-Workshop/5.3.1-SAM-Deployment/stack-status.png" alt="The existing stack shows a successful update (UPDATE_COMPLETE)." width="1000" loading="lazy"></a>
  <figcaption><em>The existing stack shows a successful update (UPDATE_COMPLETE).</em></figcaption>
</figure>

#### References

[SAM deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) · [CloudFormation – Change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)

---

[Workshop](../../) · Next → [Lab 4 · Inspect resources](../../5.3-backend-deployment/5.3.2-resource-verification/)
