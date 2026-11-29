---
title: "Deployment Results & Handover"
date: 2026-11-26
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
translationKey: "workshop-5-8"
---

### 1. Summary of Team Deliverables

**Alphabet Universe (Signly)** has been delivered end to end across its **TypeScript and CSS** learning/game frontend, **Java Spring Boot** backend, and 17 integrated AWS flows:

| Domain | Completed Implementation & Evidence |
| --- | --- |
| **Product & API Contract** | 5-word learning flow, `CHECKPOINT / FREE_PLAY / REVIEW` modes, session history, Admin portal, config audits, and Swagger UI (`5.7.1` & `5.7.2`) |
| **Network & Compute** | `alphabet-lab-vpc` (`10.20.0.0/16`), `alphabet-lab-backend-ec2` (`t3.small`, encrypted `16 GiB gp3`), `IMDSv2` IAM Role, and SSM (`5.3.1` – `5.3.3`) |
| **Data, Identity & Media** | Private `alphabet-lab-postgres` (`db.t4g.micro`), Cognito + Google OAuth2, S3 `wordmotion-topic-images`, and Polly `Joanna` (`5.4.1` – `5.4.3`) |
| **CI/CD & Edge Delivery** | GitHub → Amplify (`english-learn-game-FE`, `ap-southeast-2`) and CloudFront (`SignLy`) + AWS WAF (`Monitor/Count`) (`5.5.1` – `5.5.3`) |
| **Operations, Audit & Backups** | CloudWatch Agent + 3 Alarms → SNS `AU-LAB-EC2-Alerts`, CloudTrail `alphabetuniverse-audit-trail` → S3, and RDS backups (`5.6.1` – `5.6.3`) |
| **Resource Clean-up Register** | All 14 AWS resource deletion control locations captured without modifying live production infrastructure (`5.9`) |

---

### 2. Recorded Operational Scope & Next Steps

* **Current Scope:** RDS operates as Single-AZ across a 2-AZ DB Subnet Group; CloudFront connects to the EC2 origin over `HTTP :8080`; AWS WAF runs in `Monitor/Count` mode to profile traffic safely.
* **Hardening & Scale Roadmap:** Restrict EC2 port `8080` exclusively to the CloudFront Managed Prefix List (or adopt **CloudFront VPC Origins**), transition validated WAF rules to Block mode, and enable Multi-AZ RDS with **AWS Secrets Manager** rotation.
