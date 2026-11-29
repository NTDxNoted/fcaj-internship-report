---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event 1 Summary: Building an Internal Support & Bug-Triage AI Chatbot with Claude (26/09/2026)

### Event Objectives

- Explore a real-world enterprise use case of deploying an **internal AI Chatbot** to help employees across departments resolve operational questions quickly.
- Understand how an AI assistant intakes bug reports from non-technical teams, analyzes symptoms, and drafts structured **developer cases/tickets** for faster bug fixing.
- Learn the step-by-step workflow of building a chatbot powered by **Claude**, including *Context environment setup, Conversational Memory, Response Filtering (Guardrails)*, and *Role-based Access Control*.

### Key Highlights

#### 1. Bridging Non-Technical Departments and Engineering Teams
- Raw issue reports from business departments often lack reproduction steps or technical context, slowing down engineering triage.
- By placing an AI Chatbot at the intake layer, the bot guides employees to provide necessary details, analyzes the issue context, and formats actionable tickets for developers.

#### 2. Step-by-Step Claude Chatbot Setup & Context Engineering
- Configuring **Claude** (via API / Amazon Bedrock) with well-structured system instructions tailored to internal workflows.
- **Context Setup:** Feeding accurate domain documentation and operational runbooks into the prompt context to ground responses and minimize hallucinations.

#### 3. Memory, Response Filtering, and Access Control
- **Memory:** Maintaining multi-turn conversation state so follow-up answers stay coherent while summarizing long histories to control token usage.
- **Response Filtering (Guardrails):** Enforcing input/output guardrails so confidential credentials or restricted internal data are never leaked in bot replies.
- **Access Control & Permissions:** Ensuring each employee can only query knowledge bases permitted for their department — reinforcing the *Least Privilege* mindset studied in AWS IAM.

### Key Takeaways & Project Application

- Realized that production-grade AI chatbots depend heavily on **context quality, response guardrails, and strict permission boundaries** rather than prompt text alone.
- Applied these lessons on clean error normalization and strict `LEARNER` vs. `ADMIN` permission checks when designing our **Signly** project.

### Event Check-in Photos

{{< event-image file="event1-26092026.jpg" alt="Check-in photo at AWS Vietnam Office HCMC on 26/09/2026" caption="Figure 4.1. Check-in at the internal AI Chatbot with Claude sharing session at AWS Vietnam Office HCMC (26/09/2026)." >}}
