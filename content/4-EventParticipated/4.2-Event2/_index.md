---
title: "Fireside Chat with Dr. Werner Vogels"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Event Information

- **Event Name:** Fireside Chat with Dr. Werner Vogels
- **Date & Time:** 09:00, October 2, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee
- **Main Speaker:** Dr. Werner Vogels – Vice President & Chief Technology Officer, Amazon

## Event Overview

Fireside Chat with Dr. Werner Vogels was a special community session with **Dr. Werner Vogels**, Amazon CTO and one of the influential figures in the development of modern cloud computing. The audience included students, developers, software engineers, solution architects, DevOps engineers, and people interested in Cloud, AI, and the future of technology.

Unlike a product-focused technical workshop, the Fireside Chat was built around conversation, experience sharing, and Q&A. The discussion covered lessons from more than two decades of building systems at global scale, the development of cloud computing, the impact of AI on software engineering, and how engineers need to evolve.

What impressed me most was that AI was not presented as a replacement for developers. Instead, as AI makes code generation faster, skills such as **systems thinking, communication, problem framing, trade-off analysis, and ownership** become even more important.

## Lessons from Scale and the DynamoDB Story

One memorable theme from attendee recaps was the story of Amazon's experience with the limits of traditional database approaches as traffic grew dramatically. At very large scale, assumptions that work for smaller systems can become serious bottlenecks.

Those lessons contributed to Amazon's thinking around distributed systems and scalable data platforms, eventually leading to technologies such as Dynamo and Amazon DynamoDB.

The main lesson for me was not simply about DynamoDB. It was that **architecture is often born from real operational pain**. Technologies and patterns are valuable because they solve specific constraints.

When designing a system, I should ask questions such as:

- What happens when traffic increases suddenly?
- Which component can become the bottleneck?
- What happens when a dependency fails?
- What consistency model is actually required?
- Where can eventual consistency be acceptable?
- What is the cost of additional reliability and scalability?

This is more useful than selecting services only by feature lists.

## The “Renaissance Developer”

One of the strongest ideas from the session was the **Renaissance Developer**. In the AI era, developers can use code-generation tools to create prototypes much faster, but generating code quickly is not the same as building a good system.

A future-ready engineer should not rely only on one framework or programming language. Tools will continue to change, so more durable skills include understanding problems, learning quickly, connecting knowledge across domains, and seeing the whole system.

### Curiosity

Technology changes continuously. An engineer's value cannot depend entirely on knowing one current tool.

I learned to shift from “memorizing a tool” toward “understanding the principle.” Strong foundations in networking, distributed systems, databases, security, and system design make it easier to adapt when frameworks change.

### Systems Thinking

AI can generate a function or module quickly, but people still need to understand how modules interact.

Systems thinking includes understanding:

- Data flow across components.
- Dependencies between services.
- Failure propagation.
- Relationships among latency, reliability, consistency, and cost.
- The effect of a small change on the broader architecture.

This matters especially in cloud environments where an application is usually composed of many services rather than one program.

### Communication

Another key lesson was that engineers must communicate precisely. A user or stakeholder might say they “need AI,” but the engineer's job is to understand the real problem behind that request.

Using a more advanced technology does not help if the team has misunderstood the problem. Communication is therefore not a secondary soft skill; it is part of engineering.

### Ownership – “You build it, you own it”

The ownership message had strong value for me. AI can generate code, but responsibility remains with the person or team that ships it.

If AI-generated code contains a bug, security issue, or costly design mistake, the engineer cannot transfer responsibility to the model.

My practical workflow from this lesson is:

1. Understand the requirement first.
2. Review generated code.
3. Run tests and validate real behavior.
4. Consider security and edge cases.
5. Monitor the system after deployment.
6. Own the final result.

## AI and the Future of Software Engineering

The event changed how I think about AI in software engineering. AI reduces the time from idea to prototype and makes it possible to explore more alternatives quickly. However, this shifts rather than removes the engineer's responsibility.

As basic coding becomes faster, more value moves toward:

- Framing the right problem.
- Designing architecture.
- Defining verification criteria.
- Evaluating quality and risk.
- Understanding the entire system.
- Communicating with users and stakeholders.
- Taking responsibility for the product.

This showed me that learning Software Engineering in the AI era should not focus only on coding speed. I need to invest more in system design, testing, security, databases, networking, and analysis.

## Q&A and Community Interaction

The Q&A provided a chance to connect broad technology themes with practical questions relevant to students and early-career engineers: what to learn, how AI changes the profession, how to build strong engineering judgment, and how to create products that are actually useful.

I also learned that a strong technical question needs context and focus. This is a skill I can apply when working with mentors, teammates, and technical communities.

## Personal Reflection

This was one of the most inspiring events I attended because the discussion was not mainly about individual AWS services. It was about **becoming a better engineer**.

The strongest message for me was that tools will keep changing. Programming languages, frameworks, and AI products that are popular today may not remain dominant forever. Curiosity, systems thinking, communication, and ownership are much more durable.

The session also reinforced that a project should begin with the question “what problem are we solving?” rather than “which technology do we want to use?”

## Applying the Learning

After the event, I want to apply several practices:

- Study engineering fundamentals instead of chasing only frameworks.
- Draw system flows and dependencies in my projects to practise systems thinking.
- Review and test all AI-generated code before accepting it.
- Practise explaining architecture and trade-offs in simple language.
- Build products that real users can try so I can learn from feedback.
- Continue learning about distributed systems and cloud architecture.

## Outcomes and Value Gained

The event shifted my view of a developer from “a person who writes code” to “a person who solves problems and owns systems.” This was the most important outcome for me.

It also made clear why strong technical foundations remain important in the AI era. AI can help execute tasks, but engineers need enough knowledge to judge whether the result is correct.

## Key Takeaways

- Technology changes quickly, while curiosity, systems thinking, communication, and ownership remain valuable.
- AI can accelerate code generation but does not remove engineering responsibility.
- Strong architectures often come from solving real operational problems.
- Developers need to understand the full system, not only the component they write.
- Products should begin with real user needs rather than a desire to use a new technology.
- “You build it, you own it” remains true even when AI generates much of the code.

## Event Photos

![Two speakers holding microphones in front of the audience at the AWS office](../../images/4-EventParticipated/4.2-Event2/fireside-chat-session.jpg)

*A moment from the Fireside Chat with Dr. Werner Vogels at the AWS office in Ho Chi Minh City.*

![Community members posing together in front of the AWS logo](../../images/4-EventParticipated/4.2-Event2/fireside-chat-group.jpg)

*A group photo with First Cloud AI Journey members and the AWS community at the event.*

![Two attendees taking a selfie with the Fireside Chat title screen behind them](../../images/4-EventParticipated/4.2-Event2/fireside-chat-checkin.jpg)

*A photo with a fellow attendee at the Fireside Chat with Dr. Werner Vogels on October 2, 2026.*
