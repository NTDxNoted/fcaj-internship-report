---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Study Object Storage, AI Speech Synthesis, and Managed Identity services: **Amazon S3** (2 days), **Amazon Polly** (1 day), and **Amazon Cognito** (2 days, combined with a Friday review).
* Understand how managed AWS services work together to deliver secure authentication and cost-efficient media streaming.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Core Service 4 — Amazon S3 (Day 1/2):** <br>&emsp; + Study Object Storage (*Buckets, Object Keys, Prefixes, `Content-Type`*), Versioning, and **Block Public Access** | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html> |
| Tue | - **Core Service 4 — Amazon S3 (Day 2/2) *(Study session at AWS Office)*:** <br>&emsp; + Deep dive into **S3 Presigned URLs** for temporary read access to private images and audio <br>&emsp; + Understand why databases store permanent `object keys` rather than expiring URLs | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| Wed | - **Core Service 5 — Amazon Polly (1 day):** <br>&emsp; + Study **Amazon Polly** Text-to-Speech (`SynthesizeSpeech`): `en-US` language, voices (`Joanna`), *Standard / Neural* engines, and `MP3` output <br>&emsp; + Learn the synthesize-once-to-S3 pattern to avoid repeated TTS charges | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/polly/latest/dg/what-is.html> <br> <https://docs.aws.amazon.com/polly/latest/dg/getting-started.html> |
| Thu | - **Core Service 6 — Amazon Cognito (Day 1/2):** <br>&emsp; + Study **Cognito User Pools**, email OTP verification, *App Clients*, *Hosted UI*, and **Google OAuth 2.0** social federation | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html> <br> <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html> |
| Fri | - **Core Service 6 — Amazon Cognito (Day 2/2) & Weekly Review:** <br>&emsp; + Study **Authorization Code + PKCE (`S256`)**, `ID / Access / Refresh Tokens`, and **JWKS** token verification <br>&emsp; + Consolidate how `Cognito + Polly + S3` interact in a web application | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html> |
| Sat - Sun | - **Weekend Off:** Rest before exploring broader Infrastructure & DevOps services in Week 5 | 10/10/2026 | 11/10/2026 | - |

### Week 4 Achievements:

* Mastered private media handling with **Amazon S3 Presigned URLs** and cost-effective speech generation using **Amazon Polly**.
* Mastered public SPA authentication via **Amazon Cognito OAuth2 PKCE** and Backend JWKS verification.
