---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Finalize **official AWS Production deployment** of **Signly (Alphabet Universe)** (**AWS Amplify Hosting, Amazon CloudFront, Amazon EC2 + EBS + IAM Role, Amazon Cognito, Amazon S3, Amazon Polly**) with active **CloudWatch + SNS** monitoring and **SSM** access.
* Complete reproducible step-by-step deployment documentation, **AWS Pricing Calculator** cost/cleanup guides, and publish the bilingual **FCAJ Internship & Project Report** website on **25/11/2026** ahead of the `30/11/2026` submission deadline.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Official AWS Production Cutover & Observability Setup:** <br>&emsp; + Verify live Production stack: Frontend on **AWS Amplify** (`https://main.d3ffvw6ykpsyix.amplifyapp.com`), HTTPS API via **CloudFront** (`https://dbnmkfeh4hw8u.cloudfront.net`) forwarding to **EC2 `t3.small`** (`systemd`) <br>&emsp; + Verify **Amazon CloudWatch** logs/metrics, **Amazon SNS** email alarms, **CloudTrail** API auditing, and **SSM Session Manager** connectivity <br>&emsp; + Perform full Live Demo acceptance testing (Login -> 5-Word Study -> S3/Polly Audio -> MediaPipe Hand-Gesture Game -> Logout) | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| Tue | - **Reproducible Documentation, Cost Audit & Report Site Setup:** <br>&emsp; + Author step-by-step architecture and reproducible deployment guides (`AWS_ARCHITECTURE_AND_DEPLOYMENT_DESIGN.md` & `HUONG_DAN_DEPLOY_BE_EC2_KET_NOI_FE.md`) <br>&emsp; + Finalize **AWS Pricing Calculator** cost tables, verify remaining AWS Credits, and write post-evaluation resource *Clean-up* instructions <br>&emsp; + Set up the FCAJ Hugo report website with automated CI/CD (`hugo.yml` & `amplify.yml`) | 24/11/2026 | 24/11/2026 | <https://calculator.aws/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| Wed | - **Final Project Report Completion & Submission Preparation:** <br>&emsp; + Finalize bilingual **11-Week Daily Worklog** entries (Vietnamese & English) with complete official AWS documentation references <br>&emsp; + Verify all submission materials (**Production Link**, **Source Code Links**, **Workshop/Report Link**, Architecture Diagram) and complete final packaging on 25/11/2026 ahead of the 30/11/2026 deadline | 25/11/2026 | 25/11/2026 | <https://gohugo.io/hosting-and-deployment/hosting-on-github/> <br> <https://cloudjourney.awsstudygroup.com/> |

### Week 11 Achievements:

* Delivered a stable, monitored AWS Production deployment of **Signly (Alphabet Universe)** backed by **CloudWatch + SNS** alerts within our Free Plan credit budget.
* Completed reproducible end-to-end documentation, cost/cleanup guides, and the bilingual **First Cloud AI Journey** report website ready for final submission before `30/11/2026`.
