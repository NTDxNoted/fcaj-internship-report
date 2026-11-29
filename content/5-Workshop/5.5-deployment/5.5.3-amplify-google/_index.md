---
title: "Amplify Frontend & Sign-in Integration"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
translationKey: "workshop-5-5-3"
---

### 1. GitHub CI/CD on AWS Amplify (`english-learn-game-FE`)

The **`english-learn-game-FE`** app in **AWS Amplify Hosting** (`ap-southeast-2 — Sydney`) builds automatically from the GitHub **`main`** branch on Node 22, using a **`200 (Rewrite)`** rule to `/index.html` so SPA routes (`/callback`, `/login`, `/learn`, `/admin`) resolve cleanly:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - nvm install 22 && nvm use 22
        - npm ci
    build:
      commands:
        - npm run build
  artifacts:
    baseDirectory: dist
    files:
      - '**/*'
```

{{< workshop-image file="5.5.3-amplify.png" alt="Amplify deployment history from GitHub main" caption="Figure 5.5.3.1. Completed GitHub main deployment for english-learn-game-FE in AWS Amplify." >}}

---

### 2. Three-Way Alignment: Amplify Domain — Cognito Callbacks — Backend Allowlist

To prevent CORS rejections and OAuth `redirect_mismatch` errors, all three layers reference `https://main.d3ffvw6ykpsyix.amplifyapp.com`:
1. **Amplify Environment Variables:** `VITE_API_BASE_URL` points to the CloudFront HTTPS domain; `VITE_COGNITO_REDIRECT_URI` points to `/callback`.
2. **Cognito Hosted UI:** Matches `/callback` in *Allowed callback URLs* and `/login` in *Allowed sign-out URLs*.
3. **Backend Allowlist:** Includes the Amplify origin in `CORS_ALLOWED_ORIGINS` and `AWS_COGNITO_ALLOWED_REDIRECT_URIS`.

{{< workshop-image file="5.5.3-callbacks.png" alt="Matching Amplify domain, Cognito callbacks, and backend allowlist" caption="Figure 5.5.3.2. Synchronized domain, callback URLs, and CORS allowlist across Amplify, Cognito, and Backend." >}}
