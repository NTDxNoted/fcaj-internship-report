---
title: "Prerequisites & System Inventory"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
translationKey: "workshop-5-2"
---

### 1. Deployed System Inventory

| Component | Recorded AWS Identifier / Configuration |
| --- | --- |
| **Frontend CI/CD** | AWS Amplify app **`english-learn-game-FE`** (`ap-southeast-2`, GitHub `main` branch) |
| **Backend Compute** | EC2 **`alphabet-lab-backend-ec2`** (`t3.small`, private IP `10.20.1.50`, `16 GiB gp3`, `us-east-1`) |
| **Backend Daemon** | systemd unit **`alphabet-universe-backend.service`** (Spring Boot 4.1.1, port `8080`) |
| **Database** | Amazon RDS PostgreSQL **`alphabet-lab-postgres`** (`db.t4g.micro`, Single-AZ, encrypted `20 GiB gp2`) |
| **Media & Speech AI** | S3 bucket **`wordmotion-topic-images`** (`topic-images/`, `vocabulary-audio/`) + Polly **`Joanna`** |
| **Private S3 Routing** | VPC Gateway Endpoint **`alphabet-lab-s3-gateway`** (`vpce-01b53ae0f9f90ca02`, `com.amazonaws.us-east-1.s3`, `$0.00/mo`) |
| **HTTPS API Edge** | CloudFront Distribution **`SignLy`** (`dbnmkfeh4hw8u.cloudfront.net`) + **AWS WAF** (`Monitor/Count`) |
| **Identity** | Amazon Cognito User Pool (`us-east-1_i2fjAyM0t`) & App Client **`AlphabetUniverse`** + Google IdP |
| **Operations & Audit** | SNS **`AU-LAB-EC2-Alerts`**, 3 **`AU-LAB-EC2-*`** Alarms, CloudTrail **`alphabetuniverse-audit-trail`** |

{{< workshop-image file="5.2-deployment-record.png" alt="Version and deployment history" caption="Figure 5.2.1. Version and deployment history." >}}

---

### 2. Prerequisites for Reproducible Deployment

To reproduce the deployment end to end, prepare the following environment and tools:
* **AWS Account & Regions:** An MFA-protected AWS account with AWS Budgets alerts configured; use **`us-east-1` (N. Virginia)** for core backend/RDS/Cognito/Polly resources and **`ap-southeast-2` (Sydney)** (or `us-east-1`) for AWS Amplify Hosting.
* **External Integrations:** A **GitHub** account hosting the frontend/backend repositories, a **Google Cloud OAuth 2.0 Client** (for Cognito federation), and a free **Merriam-Webster Dictionary API** key for IPA phonetic lookup.
* **Workstation Tooling:** `Git`, `Java 21 (Amazon Corretto)`, `Maven Wrapper (./mvnw)`, `Node.js 22 + npm`, `AWS CLI v2`, and the AWS Session Manager Plugin.

---

### 3. Minimum Scoped Deployer IAM Policy

Attach the following least-privilege policy to a deployment IAM user rather than operating under Root credentials:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AlphabetUniverseDeployerScopedAccess",
      "Effect": "Allow",
      "Action": [
        "ec2:*Vpc*", "ec2:*Subnet*", "ec2:*Gateway*", "ec2:*Route*", "ec2:*SecurityGroup*",
        "ec2:RunInstances", "ec2:TerminateInstances", "ec2:StartInstances", "ec2:StopInstances",
        "ec2:Describe*", "ec2:CreateTags", "ec2:AssociateIamInstanceProfile",
        "rds:CreateDBSubnetGroup", "rds:DeleteDBSubnetGroup", "rds:CreateDBInstance",
        "rds:ModifyDBInstance", "rds:DeleteDBInstance", "rds:Describe*",
        "iam:CreateRole", "iam:DeleteRole", "iam:GetRole", "iam:PutRolePolicy",
        "iam:AttachRolePolicy", "iam:DetachRolePolicy", "iam:CreateInstanceProfile",
        "iam:AddRoleToInstanceProfile", "iam:PassRole",
        "s3:CreateBucket", "s3:DeleteBucket", "s3:ListBucket", "s3:*Object",
        "s3:PutBucketCORS", "s3:PutBucketPublicAccessBlock", "s3:PutBucketPolicy",
        "polly:SynthesizeSpeech", "cognito-idp:*", "cloudfront:*Distribution*",
        "wafv2:*", "amplify:*", "logs:*", "cloudwatch:*", "sns:*", "cloudtrail:*",
        "ssm:StartSession", "ssm:TerminateSession", "ssm:DescribeInstanceInformation"
      ],
      "Resource": "*"
    }
  ]
}
```
