---
title: "Blogs Posted"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3. </b> "
translationKey: "blogs-posted"
---

A collection of 3 technical blog posts shared with the [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) community during the internship:

### [Blog 1 — AWS KMS for Beginners: Who Can Use a Key, and How Is Large Data Encrypted?](3.1-blog1/)
Clarifies two common misconceptions when starting with **AWS Key Management Service (KMS)**: how access control relies primarily on the **Key policy** (rather than always requiring both IAM and key policies), and why large payloads must use **`GenerateDataKey` (envelope encryption)** instead of the 4,096-byte `Encrypt` API — alongside automatic key rotation, aliases, and **AWS CloudTrail** auditing.

### [Blog 2 — Mastering AWS with Claude: Why Your AI Needs a Memory](3.2-blog2/)
Explains why a terminal-native AI assistant needs a persistent Markdown **memory/context** file at the root of the codebase capturing an organization's AWS rules, security guardrails, and engineering standards — enabling consistent IaC/code generation, automated CI/CD failure triage, and proactive security checks.

### [Blog 3 — AWS Well-Architected Framework: Foundation for a Professional Cloud System *(Team Member's Post)*](3.3-blog3/)
Summarizes a community post by team member **Nguyễn Đình Đạt** introducing the **6 pillars of the AWS Well-Architected Framework** (*Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability*) and practical habits for periodically reviewing cloud architectures.
