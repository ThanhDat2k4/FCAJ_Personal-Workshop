---
title: "FCAJ Community Day"
date: 2026-10-31
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Event Information

- **Event Name:** FCAJ Community Day
- **Date & Time:** 09:00, October 31, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee
- **Organizer:** First Cloud AI Journey (FCAJ) / AWS Study Group community
- **Format:** Technical and experience-sharing sessions from industry engineers and interns

## Event Overview

FCAJ Community Day brought together engineers and First Cloud AI Journey participants to share practical lessons from learning and building with AWS.

The event covered a broad journey rather than one AWS service: an **AWS roadmap for beginners**, **AI-driven Software Factories**, a **real-time serverless architecture**, **AWS Lambda Web Adapter**, asynchronous processing with **Amazon SQS**, and **open-source contribution**.

This gave the event a useful progression: start with AWS learning, build projects, encounter real problems, improve architecture, and eventually contribute knowledge back to the technical community.

## Session 1 – AWS Roadmap for Beginners

The first session discussed how beginners can learn AWS systematically instead of studying isolated services.

Resources included AWS Study Group, AWS Skill Builder, AWS Builder Center, and AWS Cloud Quest. Each serves a different purpose, from hands-on labs to role-based learning and community content.

The most important habit I recorded was:

1. Understand the service.
2. Run a small experiment.
3. Observe errors and metrics.
4. **Clean up resources after the lab.**

Resource cleanup may sound basic, but forgotten resources can continue generating cost. This taught me that cost awareness should begin during learning, not only in production.

## Session 2 – Lessons Learned from Building Software Factories with AI

The CloudThinker sharing showed how an engineering team can apply AI throughout the software development lifecycle.

Key ideas included:

- AI coding agents can create changes so quickly that **human review** becomes a bottleneck.
- Teams should spend substantial time clarifying problems before coding.
- AI can generate diagrams, dashboards, and other artifacts for review.
- Changes should be proven with tests, screenshots, or other evidence.
- CI/CD and development environments need to keep up with faster code generation.

The key lesson for me was **evidence over confidence**. An Agent saying “the issue is fixed” is not sufficient; teams need tests, logs, and observable evidence.

## Session 3 – Building a Real-time Serverless Web Game

An FCAJ intern shared the experience of building a real-time multiplayer web game using services such as:

- AWS Lambda
- Amazon DynamoDB
- Amazon SQS
- Amazon EventBridge
- Amazon API Gateway
- Amazon Cognito
- AWS Amplify
- AWS CDK

The most useful part was the discussion of mistakes and redesigns.

### Choosing the Right Service

One example showed how using SQS for a timer-like behavior could generate a very large number of requests even when there was little user activity. The design was later changed to use EventBridge for a more suitable time-based pattern.

This taught me that a service can work technically while still being the wrong architectural choice. Workload patterns and pricing models matter.

### Least Privilege and Secret Management

The session also reinforced that permissions should not be collected into one overly powerful IAM role. Each component should have only the permissions it needs.

Secrets should also be managed through services such as Systems Manager Parameter Store or Secrets Manager rather than being exposed in code.

### Infrastructure as Code

Moving from manual Console changes to AWS CDK or CloudFormation makes infrastructure reproducible, reviewable, and version-controlled.

This represents an important shift from “doing a lab” toward engineering discipline.

## Session 4 – Re-architecting Web Applications with AWS Lambda Web Adapter

This session introduced another way of running web applications on AWS Lambda.

Instead of implementing every route as a separate Lambda function, a full Express, FastAPI, or similar web application can be packaged in a container and run through **Lambda Web Adapter**.

The lesson was that serverless does not always mean “one function per endpoint.” Architecture should follow workload requirements.

Trade-offs include:

- Cold starts.
- Concurrency.
- Latency.
- Cost.
- Application dependencies.
- Traffic routing.
- Container suitability.

## Session 5 – Asynchronous Processing with Amazon SQS

The SQS session explained how long-running work can be moved out of synchronous request paths.

A common flow is:

1. Client submits a job.
2. API returns `Pending`.
3. Job is placed into SQS.
4. A worker consumes the message.
5. Status is updated after completion.

### Visibility Timeout

When a consumer receives a message, the message remains hidden for the visibility timeout. If processing takes longer and the timeout is not extended, another consumer may receive the same message.

This is why consumers should be designed to be **idempotent**.

### Long Polling

Long polling reduces unnecessary queue requests when there are no messages, which can also reduce cost.

### Dead-Letter Queue

A DLQ stores messages that repeatedly fail so they can be investigated without blocking the main processing flow.

These are practical concepts that can be applied directly to event-driven systems.

## Session 6 – Open Source Contribution with AWS CDK

The final session discussed contributing to large open-source projects such as AWS CDK, Terraform, and Kubernetes.

A beginner does not need to start with a major feature. A realistic path is:

- Find `good first issue` items.
- Start with small updates or simple refactors.
- Read the contribution guide.
- Keep pull requests small.
- Be patient with reviews.
- Contribute consistently.

This changed my assumption that open source is only for highly experienced engineers. Small contributions are also a strong way to learn a codebase and real engineering workflows.

## Learning from Real Incidents

A major strength of Community Day was that speakers shared not only “correct architecture” but also **what went wrong and how they fixed it**.

I recorded several practical lessons:

- A wrong service choice can create cost even with low traffic.
- Broad IAM permissions are convenient at first but risky later.
- Secret management should be designed early.
- AI output should be verified with evidence.
- Queue consumers must expect duplicates.
- Infrastructure should be version-controlled.
- Budget alerts and monitoring should exist even for small projects.

## Personal Reflection

Community Day felt especially relevant because several sessions came from people close to my current learning stage.

Hearing an intern explain a real cost or architecture mistake is easier to connect with than reading only a best-practice document. It reminded me that mistakes are a normal part of learning, but engineers need to observe metrics, find causes, and turn incidents into reusable lessons.

I also learned a useful presentation pattern: describe the original situation, show the first architecture, explain the problem, present the change, and finish with the lesson.

## Applying the Learning

After the event, I want to maintain these habits:

- Clean up unused AWS resources.
- Set AWS Budgets or cost alerts for projects.
- Apply least privilege to IAM.
- Use Parameter Store or Secrets Manager for secrets.
- Design SQS consumers to be idempotent and use DLQs.
- Use IaC when infrastructure grows beyond a small lab.
- Require tests or evidence from AI coding tools.
- Find a `good first issue` to explore open-source contribution.

## Outcomes and Value Gained

The event strengthened my AWS knowledge from an operational perspective. I learned not only **how to create a service**, but also **when to use it, what can go wrong, and how to control risk**.

The sessions on AI Software Factories and open source also broadened my understanding of modern software engineering. Coding is only one part of the process; review, testing, CI/CD, documentation, and community contribution are also important.

## Key Takeaways

- Resource cleanup and cost monitoring should become habits.
- AI accelerates development, but output needs evidence.
- Choose AWS services based on workload, not only on technical possibility.
- Serverless architecture still requires understanding concurrency, retries, timeouts, and cost.
- SQS needs appropriate visibility timeout, DLQ, and idempotent consumers.
- IAM should follow least privilege and secrets should be managed securely.
- IaC makes infrastructure reproducible, reviewable, and version-controlled.
- Open-source contribution can begin with small but consistent work.

## Event Photos

![Three attendees taking a selfie in the conference room at FCAJ Community Day](../../images/4-EventParticipated/4.4-Event4/fcaj-community-day-checkin.jpg)

*A photo with fellow attendees at FCAJ Community Day, held at the AWS office in Ho Chi Minh City on October 31, 2026.*

![Speaker beside the title slide for AWS Lambda Web Functions](../../images/4-EventParticipated/4.4-Event4/fcaj-community-day-lambda-web-functions.jpg)

*Thinh Nguyen’s technical session, “AWS Lambda Web Functions – Rethinking Serverless Web Architecture,” exploring approaches to building serverless web applications on AWS.*
