---
title : "Local setup"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

# Check the project before provisioning

#### Lab 1 · 5 min · Select the revision and account

1. Complete [Prerequisites](../5.2-prerequisites/). Open PowerShell in a fresh workspace and fetch the workshop revision.

~~~powershell
git clone https://github.com/ThanhDat2k4/FinMate-AI.git
Set-Location FinMate-AI
git switch --detach 898c4992dcc9c229317dab3170e601c0ff484d0f
git rev-parse --short HEAD
py -3.12 --version
node --version
npm.cmd --version
aws --version
sam --version
~~~

2. Replace `your-lab-profile` with a configured profile. For IAM Identity Center, run `aws sso login --profile your-lab-profile` first.

~~~powershell
$env:AWS_PROFILE = "your-lab-profile"
$env:AWS_REGION = "ap-southeast-1"
aws sts get-caller-identity
~~~

3. Match Account and Arn to the lab role in the AWS console. Stop and renew the session if it expired or the account differs. Keep this shell open.

#### Lab 2 · 8 min · Test and package

1. From the directory containing `template.yaml`, isolate Python dependencies and expose the backend during tests.

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt -r tests/requirements.txt
$env:PYTHONPATH = "backend"
python -m pytest -q
Remove-Item Env:PYTHONPATH
~~~

2. Once tests pass, lint the template, package Lambda functions and install the locked frontend dependencies.

~~~powershell
sam validate --lint --region ap-southeast-1
sam build
npm.cmd ci --prefix frontend
Test-Path .aws-sam/build/template.yaml
~~~

3. Look for `Build Succeeded` and `True`. For missing modules check that `python -m pip --version` points to `.venv`. There is no application stack in the console yet.

<!-- S01 pytest and SAM build -->

#### References

[AWS CLI – Caller identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [SAM validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) · [SAM build](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html)

---

[Workshop](../) · Next → [Lab 3 · Deploy with SAM](../5.3-backend-deployment/5.3.1-sam-deployment/)
