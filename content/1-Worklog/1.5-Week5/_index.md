---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Broaden our study into **AWS Infrastructure Scaling & DevOps services** (*ALB & Auto Scaling, Docker with Amazon ECR/ECS, AWS CodePipeline/CodeBuild*, and **AWS Amplify Hosting**) to understand enterprise deployment patterns.
* Evaluate operational complexity vs. hourly costs across these DevOps services to justify a lean, credit-friendly architecture for our team project.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Scaling & Load Balancing Study — ALB & Auto Scaling (1 day):** <br>&emsp; + Study **Application Load Balancer** Layer-7 routing, Target Groups, Health Checks, and **EC2 Auto Scaling Groups** <br>&emsp; + Note hourly fixed-cost trade-offs of running an ALB continuously in a student credit budget | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html> <br> <https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html> |
| Tue | - **Container DevOps Study — Docker, Amazon ECR & Amazon ECS (1 day):** <br>&emsp; + Learn container image registries (**Amazon ECR**) and container orchestration (**Amazon ECS / AWS Fargate**) <br>&emsp; + Compare container orchestration overhead vs. running a single Spring Boot JAR via `systemd` on EC2 for an MVP | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html> <br> <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html> |
| Wed | - **Infrastructure as Code & Environment Isolation Study (1 day):** <br>&emsp; + Review **AWS CloudFormation** template basics and parameterizing dev/prod environments <br>&emsp; + Compare manual Console provisioning vs. declarative infrastructure documentation for team handover | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html> |
| Thu | - **CI/CD Pipelines Study — AWS CodeBuild, CodePipeline & AWS Amplify (Day 1/2):** <br>&emsp; + Explore custom CI/CD pipelines using **AWS CodeBuild** and **AWS CodePipeline** <br>&emsp; + Begin studying managed GitHub-connected CI/CD with **AWS Amplify Hosting** | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html> <br> <https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html> |
| Fri | - **AWS Amplify Hosting (Day 2/2) & Architectural Trade-off Review:** <br>&emsp; + Study `amplify.yml` build specifications and **SPA Rewrite (`200 Rewrite`)** rules <br>&emsp; + Document architectural rationale: selecting **AWS Amplify Hosting** + **EC2 `systemd`** over ALB/ECS for our MVP to maximize our \$200 AWS Credits while preserving a clear scale-up path | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/amplify/latest/userguide/build-settings.html> <br> <https://docs.aws.amazon.com/amplify/latest/userguide/redirects.html> |
| Sat - Sun | - **Weekend Off:** Rest before the final week of our 6-week AWS study phase | 17/10/2026 | 18/10/2026 | - |

### Week 5 Achievements:

* Gained solid foundational knowledge of **AWS DevOps & Container services** (*ALB, Auto Scaling, ECR, ECS, CodeBuild, CodePipeline*) even where we intentionally opted for leaner alternatives in our MVP.
* Mastered **AWS Amplify Hosting** CI/CD workflows and formulated clear *Well-Architected Cost Optimization* justifications for our service choices.
