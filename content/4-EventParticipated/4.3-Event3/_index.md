---
title: "AWS for Software & Financial Services Companies Day"
date: 2026-10-08
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Event Information

- **Event Name:** AWS for Software & Financial Services Companies Day
- **Date & Time:** 09:00, October 8, 2026
- **Location:** Sheraton Saigon Grand Opera Hotel
- **Role:** Attendee
- **Organizer:** Amazon Web Services (AWS)
- **Format:** Technical sessions, customer sharing, hands-on workshops, and networking

## Event Overview

AWS for Software & Financial Services Companies Day focused on a practical engineering question: **how do we move AI from an impressive demo to a system that can operate safely and reliably in production?**

The event did not focus only on models or prompts. Its sessions connected the different layers required for a complete AI system: applications, data, security, observability, migration, modernization, and engineering workflows. The afternoon workshops introduced **Kiro** and **Amazon Bedrock AgentCore**, showing how ideas from the morning sessions can become real development and deployment workflows.

The event helped me understand that successful enterprise AI is not simply “a model that produces an answer.” A production system must also be **reliable, observable, cost-aware, secure, and measurable**.

## Opening – From an AI Demo to Production

The opening framed an important question: **What separates an AI demo from a system that can run reliably in production?**

A prototype may work well in a controlled demo, but real users, real data, and real security requirements introduce additional challenges:

- Is model behavior reliable enough?
- Can the system handle traffic growth?
- Can teams monitor latency, errors, and cost?
- What data is allowed to reach the model?
- What actions can an Agent perform?
- How can an incorrect Agent decision be detected and recovered from?

This framing shifted my thinking away from asking only “which model is best?” toward understanding the full system around the model.

## Session 1 – From Prototype to Production: Solving Agentic AI's Toughest Challenges

This session covered the hardest issues in moving AI Agents into production.

### Operational Excellence

A production system must be observable and operable. For AI Agents, teams need to understand not only CPU and memory but also model latency, tool calls, token usage, error rates, and cost.

I learned that AI observability also needs to answer: **What reasoning and action path did the Agent follow before producing the final result?** Looking only at the output can make debugging very difficult.

### Data and Context

AI Agents depend heavily on context. A strong model can still make poor decisions when the data is outdated, incomplete, or wrong.

Concepts such as retrieval, RAG, short-term memory, and long-term memory helped me better understand how an Agent can maintain relevant context across multiple interactions. The goal is not to provide as much data as possible, but to provide the **right data at the right time with the right permissions**.

### Reliability and Evaluation

An important lesson was that AI should not be used for every kind of logic. Deterministic tasks such as validation, calculations, and fixed business rules are often better implemented in traditional code.

AI should handle tasks that truly benefit from reasoning or unstructured information. Combining **deterministic code with AI Agents** can reduce cost, improve predictability, and make testing easier.

Evaluation also needs to become part of the lifecycle rather than an occasional manual check.

### Trust, Security, and Guardrails

Because AI Agents can call tools and APIs, security is a core architectural requirement. Agents need identities, limited permissions, and explicit boundaries.

I learned to distinguish between “the Agent can do this” and “the Agent is allowed to do this.” Production systems need policies and guardrails around sensitive actions.

## Session 2 – Building High-Quality Data Products for AI Agents

The second session focused on data, one of the most important factors in Agent quality.

A data product for AI needs to be:

- **Trusted**
- **Contextual**
- **Traceable**
- **Governed**
- **Operational**

### Data Contracts

The concept of a data contract helped me understand how data producers and consumers can agree on schema, quality, freshness, versioning, and access.

If an Agent depends on a field whose meaning changes silently, the system can continue running while making incorrect decisions.

### Metadata and Semantic Context

Technical metadata explains columns and types, but it may not explain business meaning. Agents can also benefit from business glossaries, semantic layers, and entity relationships.

This highlighted an important idea: AI problems are not always caused by too little data. They can be caused by insufficient **context to interpret the data correctly**.

### Governance and Authorization

Even high-quality data should not automatically be available to an Agent. Access needs to be controlled across Agent identity, service roles, delegated user permissions, and policy checks before tool use.

This gave me a clearer view of AI security: authorization should be designed into the architecture, not added after the prototype is complete.

## Session 3 – Migration at Scale with Agentic AI: AWS Transform and Beyond

This session explored how AI can support cloud migration and modernization at scale.

Instead of treating migration as a fully manual process, AI can assist with discovery, dependency analysis, planning, transformation, and orchestration.

Three levels of adoption can be considered:

- **Assist:** AI supports an established human workflow.
- **Automate:** AI automates more steps while retaining approval gates.
- **Orchestrate:** Agents coordinate multiple tools and workflows across a larger migration process.

I learned that the right level of automation depends on risk and governance. High-impact actions still benefit from human approval.

## Afternoon – Hands-on Workshops

### Track A – Build with Kiro: From Spec to Working Application

This track demonstrated a **spec-driven development** workflow:

1. Clarify requirements.
2. Convert them into a structured specification.
3. Create an implementation plan.
4. Generate code through planned tasks.
5. Review and verify the result.

I found this approach especially useful because it reduces random prompting and gives AI a better-defined working boundary.

### Track B – Build & Deploy AI Agents on Amazon Bedrock AgentCore usin Vibe Coding with Kiro

This track focused on taking an AI Agent from development toward cloud deployment.

Amazon Bedrock AgentCore provides capabilities for running, managing, and scaling Agents. From a learning perspective, the important lesson was that production Agent deployment requires runtime, memory, identity, observability, and security rather than simply running a prompt script.

Kiro supports the development workflow, while AgentCore addresses the operational side of Agents.

## Customer Spotlight – Controlling AI Infrastructure Remediation

A customer session from Kyanon Digital highlighted the risks of allowing LLMs to modify infrastructure automatically.

An AI system may propose changes quickly, but without validation and scope limits, an incorrect change can affect multiple workloads.

I recorded several important safeguards:

- Define the potential blast radius.
- Validate before applying changes.
- Limit Agent permissions.
- Preserve logs and evidence.
- Provide rollback and recovery mechanisms.
- Keep human approval for high-risk actions.

## Learning from the Speakers

I also learned from the way the speakers structured technical content.

Instead of starting with a list of AWS services, they usually began with a real problem, explained why the existing approach was insufficient, and then introduced architecture patterns or services as solutions.

This gave me a useful presentation structure:

- Start with the problem.
- Explain the operational or business risk.
- Discuss options and trade-offs.
- Use architecture to show responsibilities.
- End with actionable lessons.

## Personal Reflection

This event gave me one of my clearest views of **production engineering for AI**. Before the event, much of what I had learned about AI focused on calling a model or creating a chatbot. After the event, I understood that a real AI system also involves data engineering, security, operations, and governance.

The sessions connected naturally: the first described the requirements of a production Agent, the second explained the data foundation that Agent needs, and the third expanded the concept into large-scale migration and automation. The workshops then translated those ideas into build and deployment workflows.

## Applying the Learning

I want to apply several principles from the event:

- Keep deterministic business logic outside the Agent when appropriate.
- Add logging and evaluation when building AI features.
- Use least privilege for Agent permissions.
- Check data source and freshness before using RAG.
- Write clear requirements and specifications before using AI coding agents.
- Treat deployment as the beginning of operations, not the end of the project.

## Outcomes and Value Gained

The event helped me understand **production AI engineering** at a much deeper level. I no longer see an AI Agent as only model + prompt. It is a system of model, memory, data, tools, policies, monitoring, and workflows.

This knowledge is valuable for my Cloud and AI direction because it connects AWS, software engineering, security, and AI into one architecture.

## Key Takeaways

- Production AI requires observability, security, reliability, evaluation, and cost control.
- Data for AI needs to be trusted, contextual, traceable, and governed.
- Deterministic code remains important; AI should not be used for every kind of logic.
- Agents need explicit identities and permissions before they can call tools.
- Migration and modernization can be accelerated by AI while still keeping human approval.
- Spec-driven development makes AI coding workflows more structured.
- When AI can change infrastructure, blast radius and rollback must be considered from the start.

## Event Photos

![Four attendees posing in front of the AWS event backdrop](../../images/4-EventParticipated/4.3-Event3/aws-financial-services-checkin.jpg)

*A photo with fellow attendees at AWS for Software & Financial Services Companies Day on October 8, 2026.*

![Conference room with rows of tables and two screens displaying the event title](../../images/4-EventParticipated/4.3-Event3/aws-financial-services-conference.jpg)

*The conference venue at Sheraton Saigon Grand Opera Hotel in Ho Chi Minh City.*

![Slide introducing the intermediate and advanced Workshop B on Kiro and Amazon Bedrock AgentCore](../../images/4-EventParticipated/4.3-Event3/workshop-b-introduction.jpg)

*I participated in Workshop B, “Build & Deploy AI Agents on Amazon Bedrock AgentCore using Vibe Coding with Kiro,” which focused on building and deploying AI agents on AWS.*

![Speaker beside a slide showing how to access Workshop B using a QR code](../../images/4-EventParticipated/4.3-Event3/workshop-b-access.jpg)

*The speaker guided participants through accessing the hands-on workshop environment for Kiro and Amazon Bedrock AgentCore.*
