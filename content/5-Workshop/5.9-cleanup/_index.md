---
title: "Live Demo, Cost & Resource Clean-up"
date: 2026-11-27
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
translationKey: "workshop-5-9"
---

### 1. Live Production Demo, Video & Repository Links

| Deliverable | URL / Reference |
| --- | --- |
| **Live Production Frontend (AWS Amplify)** | <https://main.d3ffvw6ykpsyix.amplifyapp.com> |
| **HTTPS API & Swagger UI (Amazon CloudFront)** | <https://dbnmkfeh4hw8u.cloudfront.net/swagger-ui/index.html> |
| **OpenAPI JSON Spec** | <https://dbnmkfeh4hw8u.cloudfront.net/v3/api-docs> |
| **GitHub Repository (Full Monorepo — FE & BE)** | <https://github.com/NTDxNoted/signly-english-learn-game> |
| **GitHub Repository (Live Amplify Frontend)** | <https://github.com/NTDxNoted/english-learn-game-FE> |
| **End-to-End Demo Video (YouTube)** | <https://youtu.be/9OHaWDznOig> |

<div style="position: relative; width: 100%; max-width: 820px; margin: 1.5rem auto; aspect-ratio: 16 / 9; border-radius: 10px; overflow: hidden; box-shadow: 0 6px 20px rgba(0,0,0,0.12);">
  <iframe
    src="https://www.youtube.com/embed/9OHaWDznOig"
    title="Signly (Alphabet Universe) — End-to-End Production Demo on AWS"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
    loading="lazy">
  </iframe>
</div>

---

### 2. Cost Estimation & Optimization Summary

* **AWS Pricing Calculator Total (730 hrs/mo, 100% On-Demand):** **`USD 46.37 / month`** (**`USD 556.44 / 12 months`**, Upfront **`USD 0.00`**) — synchronized with **Section 2 (Proposal v1.2)** screenshots (`budget-estimate-01..03.png`): EC2 `t3.small + 16 GiB EBS` (`$16.46`), VPC Public IPv4 (`$3.65`), RDS `db.t4g.micro + 20 GiB gp2` (`$13.98`), AWS WAF (`$8.06`), CloudWatch (`$0.60 + $1.40`), Amplify (`$1.77`), S3 (`$0.19`), Polly (`$0.16`), CloudTrail (`$0.10`), CloudFront/Cognito/SNS (`$0.00`).
* **Key Optimizations:** Local VPC EC2-to-RDS routing eliminates NAT Gateway fees (`-$32.85/mo`), CloudFront replaces fixed-hourly ALB fees (`-$16.43/mo`), Polly MP3s are synthesized once into S3, and backup/log retention is strictly bounded.

---

### 3. Resource Clean-up Reference (15 AWS Resources — Deletion Control Locations)

> **Scope: SCREENSHOTS ONLY — DO NOT DELETE RESOURCES WHILE GRADING IS IN PROGRESS.**  
> This section documents where each Alphabet Universe AWS resource is deleted once final FCAJ evaluation concludes and local SQL backups are archived. Every screenshot below captures the live resource name/ID, current state, and deletion control **without executing deletion**.

#### 1. AWS Amplify
* **Resource:** `english-learn-game-FE` · **Region:** `ap-southeast-2`
* **Navigation:** *Amplify → App → App settings → General settings → Delete app* ([AWS Docs](https://docs.aws.amazon.com/hands-on/latest/deploy-webapp-amplify/module-five.html))

{{< workshop-image file="5.8-cleanup-amplify.png" alt="AWS Amplify deletion control location" caption="Figure 5.9.1. AWS Amplify: deletion control — not executed." >}}

#### 2. Amazon CloudFront
* **Resource:** Distribution API `SignLy` · **Region:** `Global`
* **Navigation:** *CloudFront → Distributions → Select distribution → Disable / Delete* ([AWS Docs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html))

{{< workshop-image file="5.8-cleanup-cloudfront.png" alt="Amazon CloudFront deletion control location" caption="Figure 5.9.2. Amazon CloudFront: deletion control — not executed." >}}

#### 3. AWS WAF
* **Resource:** CloudFront Web ACL · **Region:** `Global (CloudFront)`
* **Navigation:** *WAF → Web ACLs → Select Web ACL → Disassociate / Delete* ([AWS Docs](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html))

{{< workshop-image file="5.8-cleanup-waf.png" alt="AWS WAF deletion control location" caption="Figure 5.9.3. AWS WAF: deletion control — not executed." >}}

#### 4. Amazon EC2
* **Resource:** `alphabet-lab-backend-ec2` · **Region:** `us-east-1`
* **Navigation:** *EC2 → Instances → Select instance → Instance state → Terminate (delete) instance* ([AWS Docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html))

{{< workshop-image file="5.8-cleanup-ec2.png" alt="Amazon EC2 terminate control location" caption="Figure 5.9.4. Amazon EC2: deletion control — not executed." >}}

#### 5. Amazon EBS
* **Resource:** EC2 root volume (`16 GiB gp3`) · **Region:** `us-east-1`
* **Navigation:** *EC2 → Volumes → Select volume → Actions → Delete volume* ([AWS Docs](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html))

{{< workshop-image file="5.8-cleanup-ebs.png" alt="Amazon EBS deletion control location" caption="Figure 5.9.5. Amazon EBS: deletion control — not executed." >}}

#### 6. Amazon RDS for PostgreSQL
* **Resource:** `alphabet-lab-postgres` · **Region:** `us-east-1`
* **Navigation:** *RDS → Databases → Select DB → Disable Deletion protection (post-grading) → Actions → Delete* ([AWS Docs](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html))

{{< workshop-image file="5.8-cleanup-rds.png" alt="Amazon RDS deletion control location" caption="Figure 5.9.6. Amazon RDS: deletion control — not executed." >}}

#### 7. Amazon S3 — Media Bucket
* **Resource:** `wordmotion-topic-images` · **Region:** `us-east-1`
* **Navigation:** *S3 → Buckets → Select media bucket → Empty → Delete* ([AWS Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html))

{{< workshop-image file="5.8-cleanup-s3-media.png" alt="Amazon S3 media bucket deletion control location" caption="Figure 5.9.7. Amazon S3 — media: deletion control — not executed." >}}

#### 8. Amazon S3 — CloudTrail Logs Bucket
* **Resource:** `aws-cloudtrail-logs-...` · **Region:** `us-east-1`
* **Navigation:** *S3 → Buckets → Select log bucket → Empty → Delete* ([AWS Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html))

{{< workshop-image file="5.8-cleanup-s3-logs.png" alt="Amazon S3 CloudTrail logs bucket deletion control location" caption="Figure 5.9.8. Amazon S3 — CloudTrail logs: deletion control — not executed." >}}

#### 9. Amazon Cognito
* **Resource:** Project User Pool (`AlphabetUniverse`) · **Region:** `us-east-1`
* **Navigation:** *Cognito → User pools → Project pool → Settings / User pool security → Delete user pool* ([AWS Docs](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html))

{{< workshop-image file="5.8-cleanup-cognito.png" alt="Amazon Cognito User Pool deletion control location" caption="Figure 5.9.9. Amazon Cognito: deletion control — not executed." >}}

#### 10. Amazon CloudWatch
* **Resource:** `AU-LAB-EC2-CPU-High` / `RAM-High` / `Disk-High` · **Region:** `us-east-1`
* **Navigation:** *CloudWatch → Alarms → All alarms → Select alarms → Actions → Delete* ([AWS Docs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html))

{{< workshop-image file="5.8-cleanup-cloudwatch.png" alt="Amazon CloudWatch alarm deletion control location" caption="Figure 5.9.10. Amazon CloudWatch: deletion control — not executed." >}}

#### 11. Amazon SNS
* **Resource:** `AU-LAB-EC2-Alerts` · **Region:** `us-east-1`
* **Navigation:** *SNS → Topics → Select topic → Delete* ([AWS Docs](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html))

{{< workshop-image file="5.8-cleanup-sns.png" alt="Amazon SNS topic deletion control location" caption="Figure 5.9.11. Amazon SNS: deletion control — not executed." >}}

#### 12. AWS CloudTrail
* **Resource:** `alphabetuniverse-audit-trail` · **Region:** `us-east-1`
* **Navigation:** *CloudTrail → Trails → Open Trail → Delete* ([AWS Docs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html))

{{< workshop-image file="5.8-cleanup-cloudtrail.png" alt="AWS CloudTrail trail deletion control location" caption="Figure 5.9.12. AWS CloudTrail: deletion control — not executed." >}}

#### 13. AWS IAM
* **Resource:** `AlphabetUniverseEc2BackendRole` · **Region:** `Global`
* **Navigation:** *IAM → Roles → Select role → Delete* ([AWS Docs](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html))

{{< workshop-image file="5.8-cleanup-iam.png" alt="AWS IAM role deletion control location" caption="Figure 5.9.13. AWS IAM: deletion control — not executed." >}}

#### 14. VPC Endpoint (S3 Gateway)
* **Resource:** `alphabet-lab-s3-gateway` (`vpce-01b53ae0f9f90ca02`, `com.amazonaws.us-east-1.s3`, `alphabet-lab-vpc`) · **Region:** `us-east-1`
* **Navigation:** *VPC → Endpoints → Select `alphabet-lab-s3-gateway` → Actions → Delete VPC endpoints* (delete before deleting the VPC) ([AWS Docs](https://docs.aws.amazon.com/vpc/latest/privatelink/delete-endpoint.html))

{{< workshop-image file="5.8-cleanup-vpc-endpoint.png" alt="S3 Gateway VPC Endpoint deletion control location" caption="Figure 5.9.14. VPC Endpoint (S3 Gateway): deletion control — not executed." >}}

#### 15. Amazon VPC
* **Resource:** `alphabet-lab-vpc` (`10.20.0.0/16`) · **Region:** `us-east-1`
* **Navigation:** *VPC → Your VPCs → Select VPC → Actions → Delete VPC* ([AWS Docs](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html))

{{< workshop-image file="5.8-cleanup-vpc.png" alt="Amazon VPC deletion control location" caption="Figure 5.9.15. Amazon VPC: deletion control — not executed." >}}
