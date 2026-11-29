---
title: "Self-Assessment"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my **First Cloud AI Journey (FCAJ)** internship at **Amazon Web Services Vietnam Company Limited** from **14/09/2026** through report completion on **25/11/2026** (ahead of the **30/11/2026** program conclusion), I had the opportunity to build a solid cloud engineering foundation and apply it directly to a live production project.

On our team project **Signly (Alphabet Universe)** — an interactive English vocabulary and hand-gesture learning platform on AWS — I contributed to Frontend engineering (**React 19, TypeScript, 60fps MediaPipe Hands**), **Amazon Cognito + Google OAuth2 PKCE** authentication, **Amazon S3 / Polly** pronunciation playback, **Amazon CloudFront HTTPS Proxy** integration, and deployment via **AWS Amplify Hosting** and **Amazon EC2**. Studying core AWS services steadily, attending FCAJ community sessions, and debugging real cloud issues (*Mixed Content*, *SPA Rewrites*, *Cognito Sign-out URLs*, and PostgreSQL backups) sharpened both my systems mindset and practical problem-solving skills.

Below is an objective self-assessment across the 12 evaluation criteria:

| No. | Criteria | Description & Specific Remarks | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Solid command of core AWS services (`IAM, VPC, EC2, S3, Polly, Cognito, CloudFront, Amplify, CloudWatch/SNS`), React/MediaPipe Frontend implementation, and Spring Boot integration. | ✅ | ☐ | ☐ |
| 2 | **Ability to learn & research** | Maintained a steady, deliberate study pace across Weeks 1–6 using official AWS Docs & Pricing Calculator before transitioning smoothly into end-to-end project delivery. | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Proactively enforced *Learn-before-Play* rules (`CHECKPOINT`/`REVIEW`), added automatic S3 Presigned URL renewal, improved navigation UX, and wrote Vitest unit tests. | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Delivered features, backups, and bilingual report documentation ahead of the `30/11/2026` deadline while staying mindful of AWS Credit hygiene. | ✅ | ☐ | ☐ |
| 5 | **Discipline & compliance** | Followed FCAJ rules, kept credentials/secrets out of Git repositories, attended AWS Office sessions, and participated in 4 community/technical events. | ☐ | ✅ | ☐ |
| 6 | **Progressive mindset** | Actively incorporated feedback from mentors, FCAJ admins, and teammates to polish UI/UX (replacing blocking `window.confirm` with Toast notifications, fixing logout flow). | ☐ | ✅ | ☐ |
| 7 | **Communication** | Practiced clear issue reporting with screenshots and network traces (e.g., guiding teammates step by step on Cognito Hosted UI sign-out URI configuration). | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Collaborated smoothly with Backend, Database, and Auth owners during the two-way handshake connecting Amplify, CloudFront, EC2, and Cognito. | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Maintained respectful collaboration with peers, mentors, and AWS staff throughout office sessions and live events. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Diagnosed and resolved real deployment blockers: *Mixed Content* via CloudFront HTTPS proxying, SPA `404` via Amplify `200 Rewrite`, audio transitions, and Cognito `400` logout errors. | ✅ | ☐ | ☐ |
| 11 | **Contribution to Workshop & Project** | Contributed substantially to Frontend/UX code, Vitest suites, PostgreSQL schema backup (`wordmotion_backup.sql`), 20-flow AWS architecture docs, and the bilingual Hugo report. | ✅ | ☐ | ☐ |
| 12 | **Overall** | Overall satisfactory achievement of all personal learning and team delivery goals for the FCAJ internship. | ✅ | ☐ | ☐ |

### Areas for Future Improvement

* **Infrastructure as Code (IaC) Automation:** While our deployment steps are thoroughly documented for manual reproduction, I plan to master **AWS CDK** or **Terraform** to provision VPC, EC2, S3, and CloudFront stacks declaratively.
* **Technical Presentation & English Fluency:** Continue sharpening concise architecture storytelling and presentation confidence in both Vietnamese and English.
* **Debugging Time-boxing:** Set clearer time boxes when investigating cloud integration edge cases so team sync happens earlier when needed.
