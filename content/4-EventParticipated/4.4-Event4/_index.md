---
title: "Event 4"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Event 4 Summary: Taking an AI Application from Prototype to Production (14/11/2026)

### Event Objectives

- Learn practical engineering lessons shared by **FCAJ Admins** on bridging the gap between a working local *Prototype* and a real-world *Production* deployment.
- Examine the five pillars required for production-ready AI and Cloud workloads: **Model, Security, Reliability, Scalability**, and **Cost**.

### Key Highlights

#### 1. Model Selection
- Choosing the right model means balancing accuracy, latency, and operational cost rather than defaulting to the largest model — and offloading suitable inference tasks to the client edge when real-time responsiveness is critical.

#### 2. Security
- Eliminating hardcoded secrets with **IAM Roles**, enforcing strong authentication (**Cognito OAuth2/JWT**), encrypting traffic end-to-end over HTTPS/TLS, and restricting storage access via private buckets and presigned URLs.

#### 3. Reliability & Scalability
- Ensuring automatic process recovery (`systemd`), offloading static assets and media delivery to **Amazon S3** and **CloudFront / Amplify CDN**, and configuring proactive observability (**CloudWatch Logs, Metrics & SNS Alarms**).

#### 4. Cost Optimization
- Understanding per-request and hourly pricing upfront, caching or persisting generated AI artifacts (such as synthesizing vocabulary audio once via **Polly** and storing it in **S3**), and monitoring spend with **AWS Budgets & Pricing Calculator**.

### Key Takeaways & Project Application

- Directly shaped how our team took **Signly** to AWS Production:
  - **Model & Cost:** Ran 60fps hand tracking client-side via **MediaPipe Web Workers** (zero server GPU cost and zero network lag) and cached **Amazon Polly** MP3 files in **S3**.
  - **Security & Reliability:** Applied EC2 **IAM Roles**, **Cognito PKCE**, **CloudFront + Amplify** HTTPS delivery, `systemd` auto-restarts, and **CloudWatch + SNS** alerting.

### Event Check-in Photos

{{< event-image file="event4-14112026-checkin.jpg" alt="Check-in photo at Event 4 at AWS Vietnam Office HCMC on 14/11/2026" caption="Figure 4.4. Check-in at the Prototype-to-Production AI sharing session on Floor 26, AWS Vietnam Office HCMC (14/11/2026)." >}}
