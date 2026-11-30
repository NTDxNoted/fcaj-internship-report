---
title: "Điều kiện tiên quyết & Danh mục hệ thống"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
translationKey: "workshop-5-2"
---

### 1. Danh mục tài nguyên hệ thống đã triển khai

| Thành phần | Định danh / Cấu hình ghi nhận trên AWS |
| --- | --- |
| **Frontend CI/CD** | AWS Amplify app **`english-learn-game-FE`** (`ap-southeast-2`, nhánh `main` từ GitHub) |
| **Backend Compute** | EC2 **`alphabet-lab-backend-ec2`** (`t3.small`, IP nội bộ `10.20.1.50`, EBS `16 GiB gp3`, `us-east-1`) |
| **Tiến trình Backend** | Dịch vụ systemd **`alphabet-universe-backend.service`** (Spring Boot 4.1.1, cổng `8080`) |
| **Cơ sở dữ liệu** | Amazon RDS PostgreSQL **`alphabet-lab-postgres`** (`db.t4g.micro`, Single-AZ, `20 GiB gp2` mã hóa) |
| **Lưu trữ Media & AI** | S3 bucket **`wordmotion-topic-images`** (`topic-images/`, `vocabulary-audio/`) + Polly **`Joanna`** |
| **Định tuyến S3 nội bộ** | VPC Gateway Endpoint **`alphabet-lab-s3-gateway`** (`vpce-01b53ae0f9f90ca02`, `com.amazonaws.us-east-1.s3`, `$0,00/tháng`) |
| **Điểm vào HTTPS API** | CloudFront Distribution **`SignLy`** (`dbnmkfeh4hw8u.cloudfront.net`) kèm **AWS WAF** (`Monitor/Count`) |
| **Danh tính** | Amazon Cognito User Pool (`us-east-1_i2fjAyM0t`) & App Client **`AlphabetUniverse`** + Google IdP |
| **Giám sát & Kiểm toán** | SNS **`AU-LAB-EC2-Alerts`**, 3 Alarms **`AU-LAB-EC2-*`**, CloudTrail **`alphabetuniverse-audit-trail`** |

{{< workshop-image file="5.2-deployment-record.png" alt="Phiên bản và lịch sử triển khai hệ thống" caption="Hình 5.2.1. Phiên bản và lịch sử triển khai của hệ thống." >}}

---

### 2. Điều kiện tiên quyết để tái lập môi trường (Prerequisites)

Để tự triển khai lại hệ thống từ đầu theo đúng chuẩn bài lab này, người thực hành cần chuẩn bị:
* **Tài khoản AWS & Khu vực:** Tài khoản AWS đã bật MFA và cảnh báo ngân sách AWS Budgets; sử dụng **`us-east-1` (N. Virginia)** cho hạ tầng lõi/RDS/Cognito/Polly và **`ap-southeast-2` (Sydney)** (hoặc `us-east-1`) cho AWS Amplify Hosting.
* **Tích hợp bên ngoài:** Tài khoản **GitHub** chứa repo Frontend/Backend, **Google Cloud OAuth 2.0 Client** (phục vụ đăng nhập Google qua Cognito) và khóa **Merriam-Webster Dictionary API** miễn phí để tra cứu phiên âm IPA.
* **Công cụ máy trạm:** `Git`, `Java 21 (Amazon Corretto)`, `Maven Wrapper (./mvnw)`, `Node.js 22 + npm`, `AWS CLI v2` và Session Manager Plugin.

---

### 3. Quyền IAM tối thiểu cho người triển khai (Deployer Least-Privilege Policy)

Thay vì dùng tài khoản Root, gắn chính sách giới hạn phạm vi dưới đây cho người thực hiện triển khai và dọn dẹp:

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
