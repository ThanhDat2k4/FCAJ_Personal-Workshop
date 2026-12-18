---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# How much does each AI agent cost? Tracking spend with Amazon Bedrock AgentCore and Agent Tokenomics

[Read the original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370357313729227)

“Where is my order? Can I cancel it if it doesn’t arrive tomorrow?” Answering both questions may require several tool calls and model invocations. I use one correctly resolved customer request as the unit of comparison.

## What contributes to the bill?

Model input can include instructions, history and full tool responses, even when the agent needs only a parcel status. Then there are output tokens, AgentCore Runtime compute and memory usage, Gateway calls, and the Memory features the app uses. Two agents asking the same warehouse question can create redundant calls and carry the same data into later prompts.

## Tracking costs in AgentCore

AWS announced estimated costs in AgentCore Observability as a preview on 1 December 2026, initially in Oregon, Northern Virginia and Ohio. I would start at the session, locate a request’s trace and inspect its individual spans. A missing estimate should stay missing in an average. Credits and discounts can also change the final bill.

![Figure 1. Three approaches to attributing costs to an agent](../../images/3-BlogsPosted/blog-1/01-Chi-phi-AgentCore.png)

*Three approaches to attributing costs to an agent. [Amazon Web Services](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*
![Figure 2. Compare cost and token trends in the sample CloudWatch dashboard](../../images/3-BlogsPosted/blog-1/02-CloudWatch.png)

*Compare cost and token trends in the sample CloudWatch dashboard. [Amazon Web Services](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

## Budget control and cost per correct answer

The open-source Agent Tokenomics Framework uses AgentCore and the Strands Agents SDK. The sample records turn usage through EventBridge, Lambda and DynamoDB. To block a call before it incurs cost, the app needs a budget check before invoking it.

Suppose 10,000 monthly sessions each make four standard Gateway API calls and one Search API call. At the rates used in the article, 40,000 standard calls cost USD 0.20 and 10,000 Search calls cost USD 0.25. The USD 0.45 subtotal covers these Gateway charges. Model, Runtime and Memory costs are separate.

In a separate hypothetical test, A spends USD 10 and answers 90 questions correctly, about USD 0.111 per correct answer. B spends USD 8 and answers 65 correctly, about USD 0.123 each. I would trim the order lookup response first and rerun the same questions. Reusing a status inside a single response may help, but I would refresh it before actually cancelling the order. A short clarification about which order the customer means can be worth the extra turn.

## References

- [Amazon Bedrock AgentCore adds cost visibility for every agent and fleet, plus lower-cost evaluations - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- [How cost estimates are calculated - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-how-agent-cost-is-calculated.html)
- [Observability, audit logging, and tracing for your agents - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Add memory to your Amazon Bedrock AgentCore agent - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [Monitor per-agent costs with Amazon CloudWatch - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html)
- [Introducing Agent Tokenomics Framework: govern and optimize agentic AI costs on Amazon Bedrock AgentCore | AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/introducing-agent-tokenomics-framework-govern-and-optimize-agentic-ai-costs-on-amazon-bedrock-agentcore/)
- [Amazon Bedrock AgentCore Pricing - AWS](https://aws.amazon.com/bedrock/agentcore/pricing/)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
