---
title: "Backend IAM Role"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
translationKey: "workshop-5-3-2"
---

### 1. Provisioning `AlphabetUniverseEc2BackendRole`

To eliminate static AWS Access Keys in code or configuration files, create **`AlphabetUniverseEc2BackendRole`** (Trusted entity: `ec2.amazonaws.com`) and attach it to the EC2 instance profile:

1. **Managed Operational Policies:**
   * `AmazonSSMManagedInstanceCore` (enables SSM Session Manager and Run Command).
   * `CloudWatchAgentServerPolicy` (permits RAM/Disk telemetry and log shipping).
2. **Scoped Application Policy (`AlphabetUniverseBackendAppPolicy`):**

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

{{< workshop-image file="5.3.2-role-policy.png" alt="Assigned IAM permissions on AlphabetUniverseEc2BackendRole" caption="Figure 5.3.2.1. Attached policies and scoped resource permissions on AlphabetUniverseEc2BackendRole." >}}

> **Separation of Concerns:** The instance profile supplies temporary AWS workload credentials, whereas website `Learner` and `Admin` roles are enforced by Spring Security and persisted in RDS.
