---
title: "IAM Role của Backend"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
translationKey: "workshop-5-3-2"
---

### 1. Thiết lập IAM Role (`AlphabetUniverseEc2BackendRole`)

Để tuyệt đối không lưu AWS Access Key/Secret Key tĩnh trên máy chủ hoặc GitHub, tạo IAM Role **`AlphabetUniverseEc2BackendRole`** (Trusted entity: `ec2.amazonaws.com`) gắn vào Instance Profile của EC2:

1. **Managed Policies đính kèm cho vận hành:**
   * `AmazonSSMManagedInstanceCore` (cho phép quản trị qua SSM Session Manager / Run Command).
   * `CloudWatchAgentServerPolicy` (cho phép đẩy RAM/Disk metrics và logs về CloudWatch).
2. **Inline Policy giới hạn quyền ứng dụng (`AlphabetUniverseBackendAppPolicy`):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ScopedMediaPrefixes",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::wordmotion-topic-images/topic-images/*",
        "arn:aws:s3:::wordmotion-topic-images/vocabulary-audio/*"
      ]
    },
    {
      "Sid": "PollyPronunciationSynthesis",
      "Effect": "Allow",
      "Action": ["polly:SynthesizeSpeech"],
      "Resource": "*"
    },
    {
      "Sid": "CognitoAdminAccountStatusSync",
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminDisableUser",
        "cognito-idp:AdminEnableUser"
      ],
      "Resource": "arn:aws:cognito-idp:us-east-1:*:userpool/us-east-1_i2fjAyM0t"
    }
  ]
}
```

{{< workshop-image file="5.3.2-role-policy.png" alt="Quyền IAM đã cấp cho AlphabetUniverseEc2BackendRole" caption="Hình 5.3.2.1. Các policies và phạm vi quyền trên AlphabetUniverseEc2BackendRole." >}}

> **Phân tách quyền hạn:** IAM Role chỉ cấp quyền tạm thời cho tiến trình EC2 gọi dịch vụ AWS; phân quyền người dùng ứng dụng (`Learner` / `Admin`) được kiểm soát ở tầng nghiệp vụ Spring Security và bảng `users` trong RDS.
