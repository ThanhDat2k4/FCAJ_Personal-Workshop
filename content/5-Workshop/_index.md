---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# FinMate AI
#### Overview

At the end of the day, I often remember breakfast and parking but forget to log each purchase. In FinMate AI I can describe both in one sentence, check the amounts and then save them. That small example is the starting point for this workshop.

Try **“Ăn sáng 12 nghìn, gửi xe 8 nghìn”** (12,000 VND for breakfast and 8,000 for parking). Confirming the two correct entries should add exactly 20,000 VND to expenses. Discarding the draft should leave the total unchanged. Follow both outcomes from the browser to DynamoDB.

#### Workshop route

Allow about 90 minutes for 11 labs, excluding tool installation, AWS provisioning and scheduled runs. You can stay on localhost and skip Amplify hosting. Review the cost estimate before creating a stack.

1. [Architecture and data flow](./5.1-architecture/)
2. [Prerequisites](./5.2-prerequisites/)
3. [Local setup](./5.3-backend-deployment/) · [Lab 3 · Deploy with SAM](./5.3-backend-deployment/5.3.1-sam-deployment/) · [Lab 4 · Inspect resources](./5.3-backend-deployment/5.3.2-resource-verification/)
4. [Frontend and demo](./5.4-frontend-and-features/) · [Lab 7 · Manual entries](./5.4-frontend-and-features/5.4.1-manual-transactions/) · [Lab 8 · Text input](./5.4-frontend-and-features/5.4.2-ai-text-input/) · [Labs 9–10 · Receipts and voice](./5.4-frontend-and-features/5.4.3-receipt-and-voice/) · [Lab 11 · Reports and alerts](./5.4-frontend-and-features/5.4.4-reports-and-alerts/)
5. [Testing and monitoring](./5.5-testing-and-monitoring/) · [Troubleshooting](./5.5-testing-and-monitoring/5.5.1-troubleshooting/) · [Cost and architecture review](./5.5-testing-and-monitoring/5.5.2-cost-and-well-architected/)
6. [Clean up resources](./5.6-resource-cleanup/)

#### Try the application

[Open FinMate AI](https://production.d2bw882qh0vi8h.amplifyapp.com/) · [Workshop source](https://github.com/ThanhDat2k4/FinMate-AI/tree/898c4992dcc9c229317dab3170e601c0ff484d0f)

For a walkthrough, use a test account and fictional data. Open the dashboard, enter the sample sentence, show the total before and after confirmation, then open the monthly report. Reserve failure tests and cleanup for your own lab stack.

<!-- VIDEO: FinMate AI walkthrough, demo account, hide email and tokens -->
