---
title: "Architecture Overview & Well-Architected"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
translationKey: "workshop-5-1"
---

**Alphabet Universe (Signly)** is a completed English vocabulary application combining topic imagery, AI-synthesized pronunciation, and interactive letter-arrangement games (supporting both webcam **MediaPipe Hands** gestures and mouse/keyboard input) across **Learner** and **Admin** roles. Core backend, database, and media infrastructure run in **`us-east-1` (N. Virginia)**; the **AWS Amplify** frontend is managed in **`ap-southeast-2` (Sydney)**; and **Amazon CloudFront**, **AWS WAF**, and **AWS IAM** operate globally.

### 1. System Architecture & 17 Integrated Data Flows

{{< workshop-image file="5.1-architecture.png" alt="Deployed Alphabet Universe architecture on AWS" caption="Figure 5.1.1. Deployed Alphabet Universe architecture (17 integrated flows)." >}}

| Flow # | Path | Protocol / Mechanism | Technical Role |
| --- | --- | --- | --- |
| **01** | GitHub → AWS Amplify (`ap-southeast-2`) | Git Webhook (HTTPS) | Triggers automated Node 22 TypeScript & CSS (Vite 8) builds on pushes to `main`. |
| **02** | AWS Amplify ↔ User | HTTPS + SPA `200 Rewrite` | Delivers the `dist/` SPA bundle and client-side MediaPipe Web Worker. |
| **03** | User ↔ Amazon Cognito (`us-east-1`) | HTTPS (OAuth2 + PKCE S256) | Handles email registration/login, Google federation, and `/callback` redirects. |
| **04** | User → Amazon CloudFront *(+ AWS WAF)* | HTTPS (`TLS 1.3`) | Provides the HTTPS API entry point (with WAF in `Monitor/Count` mode), eliminating Mixed Content. |
| **05** | CloudFront → Internet Gateway → EC2 | HTTP `:8080` (`CachingDisabled`) | Forwards API methods and headers (`AllViewer`) to `alphabet-lab-backend-ec2` in `Public subnet (10.20.1.0/24)`. |
| **06** | EC2 ↔ Amazon RDS (`alphabet-lab-postgres`) | Private VPC JDBC (`:5432`) | Persists users, vocabulary, progress, sessions, and config audits in `Private subnet (10.20.11.0/24)`. |
| **07** | Amazon EC2 → Amazon Cognito | HTTPS SDK / JWKS | Validates RS256 JWT tokens and runs `AdminDisableUser` / `AdminEnableUser`. |
| **08** | Amazon EC2 → Amazon Polly | AWS SDK (`SynthesizeSpeech`) | Synthesizes English MP3 pronunciation using voice `Joanna` (`Standard` engine). |
| **09** | Amazon EC2 → Amazon S3 (`wordmotion-topic-images`) | AWS SDK (`PutObject / Presign`) | Stores assets in `topic-images/` and `vocabulary-audio/`, issuing **15-minute Presigned URLs**. |
| **10** | Amazon S3 → User | HTTPS Presigned GET URL | Streams images and MP3s directly from private S3 to the browser. |
| **11** | AWS IAM ⇢ Amazon EC2 | IMDSv2 Instance Profile | Supplies temporary credentials via `AlphabetUniverseEc2BackendRole` with zero static keys. |
| **12** | Amazon EC2 → Amazon EBS | NVMe Block Storage (`16 GiB gp3`) | Encrypted root volume storing OS, Java 21 runtime, JAR, and local files. |
| **13** | AWS Systems Manager ⇢ Amazon EC2 | SSM Session Manager | Keyless remote shell management without opening SSH port `22`. |
| **14** | Amazon EC2 → Amazon CloudWatch | CloudWatch Agent | Ships CPU, `mem_used_percent`, `disk_used_percent`, and operational logs. |
| **15** | Amazon CloudWatch → Amazon SNS | Topic `AU-LAB-EC2-Alerts` | Publishes email notifications from 3 EC2 threshold alarms. |
| **16** | AWS CloudTrail ⇢ Amazon S3 (Logs) | Trail `alphabetuniverse-audit-trail` | Delivers management events and S3 media data events into `aws-cloudtrail-logs-...`. |
| **17** | Amazon RDS → Amazon CloudWatch | Native RDS Metrics | Tracks CPU, connections, and free storage on `alphabet-lab-postgres`. |

---

### 2. AWS Well-Architected Framework Alignment

| Pillar | Implementation in Alphabet Universe |
| --- | --- |
| **Operational Excellence** | Automated GitHub-to-**Amplify** CI/CD, self-healing `systemd` (`alphabet-universe-backend.service`), **SSM** management, and dual auditing via **CloudTrail** and `game_config_audits`. |
| **Security** | Segmented `alphabet-lab-vpc` subnets, mandatory `IMDSv2` + **IAM Role**, closed SSH `22`, encrypted EBS/RDS volumes, and **S3 Block Public Access** with 15-minute Presigned URLs. |
| **Reliability** | RDS automated backups (`1-day` retention) + `Deletion protection`, per-session question/config snapshots, and proactive **CloudWatch + SNS** email alerting. |
| **Performance Efficiency** | Client-side hand-gesture inference, edge TLS termination via **CloudFront**, and direct S3 media streaming. |
| **Cost Optimization** | Single-synthesis **Polly** MP3 reuse, **CloudFront Always Free Tier** instead of ALB, and NAT-free local VPC routing to RDS. |
| **Sustainability** | Eliminates redundant TTS synthesis and avoids idle server-side GPU compute. |
