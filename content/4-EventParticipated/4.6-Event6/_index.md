---
title: "AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 4.6. </b> "
---


## Event Information

- **Event Name:** AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City
- **Date & Time:** 09:00, December 5, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee and contestant in the Build Time hands-on challenge
- **Organizer:** AWS Student Builder Group at HUFLIT, First Cloud AI Journey, and the AWS Vietnam community
- **Format:** Watch Party + Tech Talk + 90-minute Build Challenge using Kiro

## Event Overview

At the Ho Chi Minh City Watch Party, I watched highlights from the Kiro session at AWS re:Invent 2026. The talk on AI-SDLC raised a question I got to explore that same morning. When AI can produce code so quickly, how do I know the application meets the brief?

I entered **Build Time** as an individual contestant. I had 90 minutes to build an online store for Take Ownership using Kiro Crew and the Agent Works workflow.

## Event Agenda

The published agenda included:

| Time | Activity |
|---|---|
| 09:00 | Opening Remarks |
| 09:10 | Watch Party – Highlights of the Kiro Session at AWS re:Invent 2026 |
| 09:25 | Tech Talk: Kiro and AI-SDLC |
| 09:45 | Full-Stack App Build Challenge Reveal |
| 09:55 | Build Time – 90-minute Mini Hackathon with Kiro |
| 11:25 | Lucky Spin / judging time |
| 11:40 | Awards Ceremony & Closing |

The agenda was short and focused, leaving most of the event for building rather than only listening.

## Watch Party – Kiro at AWS re:Invent 2026

The opening content introduced how AWS is evolving the software development experience with AI.

Kiro is not only an autocomplete tool. The workflow presented AI as support across the lifecycle: requirements, specification, planning, implementation, and verification.

The key lesson for me was that **AI-SDLC does not mean “AI builds the entire product without engineers.”** AI can accelerate execution, while developers still control requirements, architecture, and verification.

## Tech Talk – Kiro and AI-SDLC

### Requirements Before Code

One of the strongest lessons was that output quality depends heavily on requirement quality.

If the instruction is only “build an e-commerce website,” AI must guess the data model, business rules, user flow, validation, and UI. The result may run but still be wrong.

When requirements clearly define entities, rules, flows, and acceptance criteria, AI has a much better chance of producing consistent output.

This made me realize that writing specifications becomes more important as AI coding tools become more capable.

### Planning and Decomposition

A full-stack application includes frontend, backend, database, API, validation, testing, and sometimes deployment.

Instead of asking an Agent to handle everything in an uncontrolled step, the work can be broken into clear tasks with dependencies.

This resembles project management in an engineering team, except AI Agents can execute parts of the implementation.

### Verification

Fast AI-generated code still requires testing.

Developers need to:

- Run unit tests.
- Run integration tests.
- Check the browser.
- Test real user flows.
- Inspect logs and errors.
- Validate business rules such as stock and order state.

This reinforces the principle of **evidence over confidence**: an Agent saying “done” is not evidence that the system is correct.

## Full-Stack Build Challenge – Take Ownership

Take Ownership sells refurbished laptops, phones and tablets. The shop had been taking orders through chat and keeping device details in a spreadsheet. My task was to build a full-stack webshop where customers could choose a device and the owner could manage orders.

### Storefront and cart

I added search by name and filters for device category and condition grade. Customers can view a product, select a quantity, edit their cart and place an order.

### Device condition

Price alone tells a buyer little about the difference between two phones of the same model. I displayed the condition grade and battery health percentage on each product card. The detail page explains the grade and shows how many units are available.

### Admin

I built pages for managing products and orders. The owner can add and edit products, update order status and see which items are running low.

### Business rules

The API checks availability and deducts stock when an order is placed. Cancelling the order restores the quantities ordered. Shipping costs VND 30,000 for subtotals below VND 500,000 and is free from VND 500,000 upward.

## My Tech Stack

- **Frontend:** React, TypeScript and Vite
- **Backend:** Python and FastAPI
- **Database:** SQLite with SQLAlchemy
- **Development tools:** Kiro Crew with the Agent Works workflow
- **Version control:** Git and GitHub

Checkout illustrates how the pieces fit together in my submission. The frontend sends product IDs and quantities to `POST /api/orders`. The backend calculates the subtotal and shipping fee before saving the order in SQLite.

## What I Learned During Build Time

I found vibe coding with Kiro Crew a little difficult at first. As I got more familiar with the tool, I found it easier to judge the output when I could describe a specific shopping scenario.

### Write a requirement I can check

“Free shipping on large orders” leaves the threshold open to interpretation. Comparing carts worth VND 499,999 and VND 500,000 gives me a precise way to check the boundary in this brief.

### Prioritize the required features

I worked individually from 09:55 to 11:25. For a 90-minute challenge, I would prioritize the work in this order:

1. Complete the path from selecting a device to placing an order.
2. Check the order and stock levels in the admin view.
3. Leave time to review the submission.
4. Add extras once the main flow is stable.

### Budget time and Kiro credits

Each revision takes time and uses credits. I found an example with a specific input and expected result more useful than a long prompt that left the conditions vague.

### Review the generated code

A checkout confirmation alone tells me little about inventory. I need to check the quantities after the order is placed and again after it is cancelled.

## The “Take Ownership” Mindset

The challenge name also connects well with engineering responsibility.

When using AI, developers still need to **take ownership** of:

- Requirements.
- Architecture.
- AI-generated code.
- Testing.
- Bugs.
- Cost.
- User experience.

This strongly connects to the ownership message from the earlier Fireside Chat with Dr. Werner Vogels: AI is a tool, not a place to transfer responsibility.

## Networking and Community

The event also created opportunities to meet students and builders working with Cloud, AI, and Software Engineering.

A mini hackathon encourages natural technical conversations because everyone is solving a similar problem. Different approaches to task decomposition, specification, and testing can be compared in real time.

I learned that community events provide value not only from speakers but also from the people building alongside you.

## Personal Reflection

At earlier events, I heard speakers describe how AI could help with development. This time I had to decide for myself when a feature was ready and I could move on. That decision is what I remember most about the 90 minutes.

## Applying the Workflow to Software Development

After using Kiro Crew with the Agent Works workflow, I want to apply spec-driven development throughout the AI-SDLC.

1. Before writing code, I’ll describe the user action, the expected outcome and one case that could cause an error.
2. In each prompt for Kiro Crew, I’ll specify what to change, which behaviors to preserve and how to check the result.
3. Under a tight deadline, I’ll prioritize the main user flow and set aside time to review the code, run tests and fix issues.
4. I’ll compare the actual behavior with the specification. For example, if a user clicks Submit twice in quick succession, the system should create only one order.

## Outcomes and Value Gained

**I completed all the required features and successfully submitted my webshop within 90 minutes.** Despite my initial difficulty with Kiro Crew, I learned to budget time for both implementation and reviewing the rules that customers and the shop owner rely on.

[My Take Ownership submission on GitHub](https://github.com/ThanhDat2k4/take-ownership-Thanhdat)

## Key Takeaways

- Clear requirements and specifications matter more than long but unstructured prompts.
- AI can accelerate implementation, but developers still make decisions and remain responsible.
- In time-limited challenges, finish the core requirements before extras.
- Testing and manual verification remain necessary even when AI generates the code.
- Small milestone commits reduce risk.
- AI credits, time, and context are resources that need management.
- AI-SDLC is strongest when automation is combined with human review and ownership.
- Community build challenges provide rapid learning by exposing multiple approaches to the same problem.

## Event Photos

![Attendees seated at laptops while a group poses for a photo at the front of the room](../../images/4-EventParticipated/4.6-Event6/aws-reinvent-watch-build-party.jpg)

*A glimpse of the AWS re:Invent 2026 Watch & Build Party in Ho Chi Minh City, bringing together First Cloud AI Journey members and the AWS community.*

![Three participants taking a selfie beside their laptops in the Build Time area](../../images/4-EventParticipated/4.6-Event6/aws-reinvent-build-time.jpg)

*A photo with fellow participants at the Build Time challenge, where I built the Take Ownership full-stack webshop in 90 minutes using Kiro Crew and the Agent Works workflow.*
