---
title: "Sharing and Feedback"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 7. </b> "
translationKey: "feedback-7"
---

Through the **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** program, I had the opportunity to study at the AWS Vietnam Office, exchange ideas with mentors and admins, and build **Alphabet Universe (Signly)** alongside my teammates. Below are my honest reflections and suggestions from the internship.

### General Feedback

#### 1. Learning and Working Environment
The workspace at the **AWS Vietnam Office (26th Floor, Bitexco Financial Tower)** is welcoming, focused, and clearly organized. Studying on-site with teammates or joining hybrid sessions like the **AWS Cloud & AI Day Vietnam 2026 Watch Party** made it easy to stay concentrated and have straightforward technical discussions.

#### 2. Support from Mentors & FCAJ Admins
FCAJ Mentors and Admins were approachable, candid, and practical — from reviewing project feasibility early on to sharing real-world lessons in sessions like **Taking AI from Prototype to Production** and the **CTO Sharing Session**. Rather than handing out copy-paste fixes, they guided us to question security, cost trade-offs, and resource clean-up so we truly understood our own system.

#### 3. Relevance to Information Technology Studies
The program connected university software engineering concepts (Web Frontend, Backend APIs, Relational Databases) directly with real production deployment on AWS, making the coursework feel much more concrete and useful.

#### 4. Learning and Skill Development
Across 11 weeks, my biggest gain was not just touching AWS services (*EC2, S3, Polly, Cognito, CloudFront, Amplify, CloudWatch*), but practicing systematic troubleshooting — reading logs, inspecting browser Network traces, reasoning through *AWS Well-Architected* trade-offs, and testing clean optimization paths.

#### 5. Team Culture and Collaboration
Our team kept roles and expectations clear. Whenever integration bugs surfaced (*CORS*, *Redirect URIs*, *Presigned URL expiry*), everyone stayed calm, isolated root causes step by step, and verified fixes together until Signly ran cleanly over HTTPS.

#### 6. Program Support & Enablement
Having clear Workshop milestones, access to study resources, flexible scheduling, and curated technical events (*Internal Claude Chatbot Design, AWS Cloud & AI Day Watch Party, CTO Talk, AI Prototype to Production*) gave our cohort a structured and motivating roadmap.

---

### Further Reflections

* **What did you appreciate most during the internship?**  
  Seeing **Signly** run completely end-to-end on AWS over HTTPS — signing in via Cognito + Google OAuth2, playing Polly/S3 pronunciation audio, and spelling words through real-time webcam hand gestures without depending on any `localhost` server.

* **What do you think the program could improve for future interns?**  
  Sharing a short **"Common Cloud Integration Pitfalls" cheat sheet** for newcomers (such as CloudFront Free Plan WAF permission quirks, handling *Mixed Content* between HTTPS frontends and HTTP EC2 origins, and matching Cognito `Allowed sign-out URLs`) would help teams troubleshoot faster during final integration. Adding a few informal ice-breaker sessions early on could also help students connect more easily.

* **Would you recommend this internship to your friends? Why?**  
  **Yes, definitely.** FCAJ goes well beyond passive tutorials — it pushes students to reason through architecture, justify costs, debug real cloud issues, and ship a working system end-to-end.

---

### Suggestions & Expectations

* **What would you suggest to improve the internship experience?**  
  Consider hosting a short hands-on clinic on **Infrastructure as Code (AWS CDK / Terraform)** alongside the existing deployment guides so students can practise reproducible cloud setups early.

* **Would you like to continue participating in this program in the future?**  
  Yes — I would gladly stay involved in future community events, talks, or advanced tracks to deepen my AWS architecture skills and learn from experienced practitioners.

* **Any other feedback you would like to share:**  
  Thank you to the AWS Vietnam mentors, FCAJ admins, and my teammates for a clear, practical, and memorable 11-week journey.
