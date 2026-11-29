---
title: "Frontend Amplify & Đồng bộ Đăng nhập"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
translationKey: "workshop-5-5-3"
---

### 1. CI/CD tự động trên AWS Amplify (`english-learn-game-FE`)

Ứng dụng **`english-learn-game-FE`** trên **AWS Amplify Hosting** (`ap-southeast-2 — Sydney`) kết nối trực tiếp nhánh **`main`** của GitHub để tự động build giao diện TypeScript và CSS (Vite) trên Node 22 và cấu hình quy tắc **`200 (Rewrite)`** về `/index.html` cho các đường dẫn SPA (`/callback`, `/login`, `/learn`, `/admin`):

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

{{< workshop-image file="5.5.3-amplify.png" alt="Lịch sử build và triển khai nhánh main trên AWS Amplify" caption="Hình 5.5.3.1. Ứng dụng english-learn-game-FE triển khai tự động từ nhánh main trên AWS Amplify." >}}

---

### 2. Đồng bộ 3 chiều: Domain Amplify — Cognito Callback — Backend Allowlist

Để luồng đăng nhập Google OAuth2 và gọi REST API không xảy ra lỗi `CORS` hoặc `redirect_mismatch`, ba cấu hình được đối chiếu khớp hoàn toàn cùng một tên miền `https://main.d3ffvw6ykpsyix.amplifyapp.com`:
1. **Biến môi trường Amplify:** `VITE_API_BASE_URL` trỏ về domain HTTPS CloudFront; `VITE_COGNITO_REDIRECT_URI` trỏ về `/callback`.
2. **Cognito Hosted UI:** Khai báo khớp `/callback` trong *Allowed callback URLs* và `/login` trong *Allowed sign-out URLs*.
3. **Backend Allowlist:** Khai báo khớp domain Amplify trong `CORS_ALLOWED_ORIGINS` và `AWS_COGNITO_ALLOWED_REDIRECT_URIS`.

{{< workshop-image file="5.5.3-callbacks.png" alt="Đối chiếu đồng bộ domain Amplify, Cognito Callback và cấu hình Backend" caption="Hình 5.5.3.2. Đối chiếu tên miền triển khai Amplify với cấu hình Callback/CORS trên Cognito và Backend." >}}
