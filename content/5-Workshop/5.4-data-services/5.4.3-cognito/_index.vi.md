---
title: "Amazon Cognito & Đăng nhập Google"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
translationKey: "workshop-5-4-3"
---

### 1. Cấu hình Cognito User Pool & App Client

1. Khởi tạo **Amazon Cognito User Pool** tại `us-east-1` hỗ trợ đăng ký/xác thực bằng email.
2. Cấu hình **App Client (`AlphabetUniverse`)** & **Hosted UI**:
   * **OAuth grant type:** `Authorization code grant` (kết hợp **PKCE S256**).
   * **OpenID Connect scopes:** `openid`, `email`, `profile`, `aws.cognito.signin.user.admin`.
   * **Allowed callback URLs:** `https://main.d3ffvw6ykpsyix.amplifyapp.com/callback` (và `http://localhost:3000/callback`).
   * **Allowed sign-out URLs:** `https://main.d3ffvw6ykpsyix.amplifyapp.com/login` (và `http://localhost:3000/login`).

{{< workshop-image file="5.4.3-app-client.png" alt="Cấu hình App Client và OAuth trên Amazon Cognito" caption="Hình 5.4.3.1. Cấu hình App Client, Callback URLs, Sign-out URLs và OAuth Scopes trên Cognito." >}}

---

### 2. Liên kết Google Identity Provider & Luồng đồng bộ Backend

1. Trong **Social and external providers**, thêm **Google** với Client ID/Secret từ Google Cloud Console, ánh xạ thuộc tính `email` và `name` và bật Google cho App Client.
2. **Luồng xác thực thực tế:** Trình duyệt chuyển hướng qua Cognito Hosted UI → Google → nhận `code` tại `/callback` → Frontend gửi `code`, `redirectUri` và `codeVerifier` (PKCE) tới **`POST /api/auth/google`** để Backend đổi token → gọi tiếp **`POST /api/auth/sync`** đồng bộ hồ sơ cùng `role` (`learner/admin`) và `status` (`ACTIVE/BLOCKED`) trong bảng `users` của RDS.

{{< workshop-image file="5.4.3-google-provider.png" alt="Liên kết Google Identity Provider trên Cognito" caption="Hình 5.4.3.2. Cấu hình Google Identity Provider và ánh xạ thuộc tính trong Cognito." >}}
