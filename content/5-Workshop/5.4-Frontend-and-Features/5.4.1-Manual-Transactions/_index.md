---
title : "Lab 7 · Manual entries"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

# Set up a baseline · 9 min

1. Use the Lab 5 or 6 frontend. Register test mailbox A, enter the verification code and sign in with the password. Check for Confirmed in Cognito → Users and a 200 response to `GET /me` in Network. Check spam and the user pool before requesting another code.
2. Start with an empty current month. Record 120,000 VND income and set a 25,000 VND budget. Create a test category, enter a 3,000 VND expense without an attachment and edit it to 4,000. Reload to check the new value.
3. Delete the custom category, choosing a destination (`moveTo`). Verify the expense moved, then delete the test expense. In DynamoDB → Explore items, query A’s PK. Check that the dashboard shows 120,000 VND income and zero expenses.
4. Open a private window with test account B. Its ledger should be empty. Return to A for the remaining labs. If both see the same data, stop and inspect the session and `sub`.

<!-- S11 baseline account A -->

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.1-Manual-Transactions/manual-entry.png"><img src="../../../images/5-Workshop/5.4.1-Manual-Transactions/manual-entry.png" alt="The manual expense form before entering or saving any data." width="1000" loading="lazy"></a>
  <figcaption><em>The manual expense form before entering or saving any data.</em></figcaption>
</figure>

<figure align="center">
  <a href="../../../images/5-Workshop/5.4.1-Manual-Transactions/dashboard-totals.png"><img src="../../../images/5-Workshop/5.4.1-Manual-Transactions/dashboard-totals.png" alt="The three dashboard totals used to reconcile the period. Account amounts are masked." width="1000" loading="lazy"></a>
  <figcaption><em>The three dashboard totals used to reconcile the period. Account amounts are masked.</em></figcaption>
</figure>

#### References

[Amplify – Sign up](https://docs.amplify.aws/react/frontend/auth/sign-up/) · [API Gateway – Cognito](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html)

---

[Workshop](../../) · Next → [Lab 8 · Text input](../../5.4-frontend-and-features/5.4.2-ai-text-input/)
