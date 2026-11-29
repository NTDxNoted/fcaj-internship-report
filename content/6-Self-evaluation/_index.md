---
title: "Self-evaluation"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
translationKey: "self-evaluation-6"
---

During the **First Cloud AI Journey (FCAJ)** internship at **Amazon Web Services Viet Nam Company Limited** from **14/09/2026** through report completion on **29/11/2026** (ahead of the **30/11/2026** program conclusion), I had the opportunity to apply cloud engineering fundamentals directly to a working production project.

On our team project **Signly (Alphabet Universe)** — an interactive English vocabulary and hand-gesture learning web application on AWS — I worked primarily on the Frontend (**TypeScript and CSS**, **60fps MediaPipe Hands**), **Amazon Cognito + Google OAuth2 PKCE** authentication flow, **Amazon S3 / Polly** audio playback, **Amazon CloudFront HTTPS Proxy** integration, and deployment via **AWS Amplify Hosting**. Rather than being a textbook-first learner, I work best by reasoning through real problems, testing practical approaches, and finding clean, cost-effective paths. Debugging real cloud issues (*Mixed Content*, *SPA Rewrites*, *Cognito Sign-out URLs*, and gesture latency) helped me sharpen both my troubleshooting mindset and teamwork clarity.

### Self-evaluation Table

To reflect objectively and modestly on my internship performance, I assess myself across the 12 criteria below:

| No. | Criteria | Description & Specific Remarks | Good | Fair | Average |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Professional knowledge & skills** | Applied core AWS services (`IAM, VPC, EC2, S3, Polly, Cognito, CloudFront, Amplify, CloudWatch/SNS`) and TypeScript/CSS Frontend work to production; still at a foundational level on deeper AWS internals. | ☐ | ✅ | ☐ |
| 2 | **Ability to learn & research** | Although not keen on studying theory for its own sake, I pick up core concepts fairly quickly when applying them to real tasks — though I can sometimes skim past finer details instead of reading thoroughly. | ☐ | ✅ | ☐ |
| 3 | **Proactiveness** | Proactively sought cleaner and more efficient paths (e.g., CloudFront HTTPS Reverse Proxy instead of an idle ALB, auto-renewing S3 Presigned URLs, *Learn-before-Play* guards, and Vitest coverage). | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Followed through on assigned tasks, verified end-to-end stability, stayed mindful of AWS Credit usage, and delivered bilingual report sections ahead of the `30/11/2026` deadline. | ✅ | ☐ | ☐ |
| 5 | **Discipline & compliance** | Practiced practical, clear-headed discipline rather than rigid formality — kept secrets/credentials out of Git, respected milestones, and participated in 4 FCAJ events. | ☐ | ✅ | ☐ |
| 6 | **Progressive mindset** | Open to clear, constructive feedback and willing to iterate and re-test multiple approaches until UX and integration issues were cleanly resolved. | ☐ | ✅ | ☐ |
| 7 | **Communication** | Communicated directly and clearly with screenshots, network logs, and step-by-step reproduction notes (such as aligning Cognito Hosted UI sign-out URLs with teammates). | ✅ | ☐ | ☐ |
| 8 | **Teamwork** | Collaborated smoothly and transparently with Backend, Database, and Auth owners during the two-way integration across Amplify, CloudFront, EC2, and Cognito. | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Maintained a respectful, open, and straightforward attitude with mentors, FCAJ admins, and teammates throughout office sessions and events. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving & troubleshooting** | My strongest area — enjoys logical root-cause analysis and iterative testing to resolve real blockers (*Mixed Content*, Amplify `200 Rewrite`, S3 audio playback, Cognito `400` logout, and webcam tracking latency). | ✅ | ☐ | ☐ |
| 11 | **Contribution to Workshop & Project** | Contributed directly to Frontend/UX code, Vitest suites, PostgreSQL schema backup (`wordmotion_backup.sql`), and the bilingual Hugo report; can deepen direct hands-on ownership of backend/IaC infrastructure next. | ☐ | ✅ | ☐ |
| 12 | **Overall** | Completed my personal and team goals with strong practical troubleshooting and teamwork, while recognizing clear room to deepen AWS fundamentals. | ☐ | ✅ | ☐ |

### Areas for Future Improvement

* **Strengthen Systematic AWS Fundamentals:** Because I naturally prefer hands-on optimization and troubleshooting over reading long theory, I need to invest more structured time into core AWS internals so I can not only make systems work but also justify architectural trade-offs with deeper rigor.
* **Build Independent Deployment & IaC Skills:** Practise provisioning core AWS stacks independently — both manually and declaratively with **AWS CDK** or **Terraform** — reducing reliance on helper tools while keeping environments reproducible and clean.
* **Time-box Iterative Experimentation:** Because I enjoy testing alternative fixes and optimizations, setting clearer time boxes during debugging will help balance thorough experimentation with overall delivery pace.
