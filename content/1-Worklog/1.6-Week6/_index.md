---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Conclude our 6-week AWS & DevOps study phase by learning Edge CDN and DevOps Observability services: **Amazon CloudFront** (2 days), **AWS Systems Manager (SSM)**, **AWS CloudTrail**, and **Amazon CloudWatch + Amazon SNS** (2 days).
* Finalize our 20-flow AWS Architecture Diagram and prepare a monthly cost estimate using the **AWS Pricing Calculator** ahead of End-to-End project implementation in Week 7.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Amazon CloudFront Study (Day 1/2):** <br>&emsp; + Study **CDN** concepts (*Distributions, Edge Locations, Origins, Cache Behaviors, TTL*), **OAC** for private S3 buckets, and `Redirect HTTP to HTTPS` | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| Tue | - **Amazon CloudFront Study (Day 2/2):** <br>&emsp; + Learn how to configure CloudFront as an **HTTPS Reverse Proxy** in front of EC2 `:8080` (`CachingDisabled`, `AllViewerExceptHostHeader`) <br>&emsp; + Understand how this solves browser *Mixed Content* blocks with zero ALB hourly fees | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-viewers-to-cloudfront.html> |
| Wed | - **DevOps Operations & Auditing — AWS Systems Manager & AWS CloudTrail *(Study session at AWS Office)*:** <br>&emsp; + Study **SSM Session Manager** for secure browser/CLI server administration without broad SSH exposure <br>&emsp; + Study **AWS CloudTrail** for auditing Console, CLI, and SDK API activity | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> <br> <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| Thu | - **Observability & Alerting — Amazon CloudWatch & Amazon SNS (1 day):** <br>&emsp; + Distinguish *Metrics, Logs, Alarms*, **CloudWatch Agent** setup, and Log Group retention <br>&emsp; + Learn how **CloudWatch Alarms** publish to **Amazon SNS** topics to send automated DevOps email alerts | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| Fri | - **6-Week Study Synthesis & AWS Pricing Calculator Day:** <br>&emsp; + Finalize the 20-flow **Signly (Alphabet Universe)** AWS Architecture Diagram in `draw.io` <br>&emsp; + Build a detailed monthly cost estimate in **AWS Pricing Calculator** covering EC2 `t3.small`, EBS, S3, Polly, CloudFront, Amplify, Cognito, and CloudWatch | 23/10/2026 | 23/10/2026 | <https://calculator.aws/> <br> <https://aws.amazon.com/architecture/icons/> |
| Sat - Sun | - **Weekend Off:** Rest and recharge before starting our 4-week End-to-End project implementation phase | 24/10/2026 | 25/10/2026 | - |

![Finalized 20-Flow Signly AWS Architecture Diagram](/images/signly-aws-architecture.jpg)

### Week 6 Achievements:

* Completed the full **6-week AWS & DevOps foundation phase**, mastering edge proxying and operational monitoring (**CloudFront, SSM, CloudTrail, CloudWatch + SNS**).
* Produced our official AWS Architecture Diagram and **AWS Pricing Calculator** cost projection ready for Week 7 implementation.
