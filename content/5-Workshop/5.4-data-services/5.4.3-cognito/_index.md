---
title: "Amazon Cognito & Google Sign-in"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
translationKey: "workshop-5-4-3"
---

### 1. Cognito User Pool & App Client Setup

1. Create an **Amazon Cognito User Pool** in `us-east-1` with email verification.
2. Configure **App Client (`AlphabetUniverse`)** & **Hosted UI**:
   * **OAuth grant:** `Authorization code grant` with **PKCE S256**.
   * **Scopes:** `openid`, `email`, `profile`, `aws.cognito.signin.user.admin`.
   * **Allowed callback URLs:** `https://main.d3ffvw6ykpsyix.amplifyapp.com/callback` (plus `http://localhost:3000/callback`).
   * **Allowed sign-out URLs:** `https://main.d3ffvw6ykpsyix.amplifyapp.com/login` (plus `http://localhost:3000/login`).

{{< workshop-image file="5.4.3-app-client.png" alt="Cognito App Client and OAuth settings" caption="Figure 5.4.3.1. Cognito App Client OAuth grants, scopes, and callback/sign-out URLs." >}}

---

### 2. Google Identity Provider & Backend Token Synchronization

1. Register **Google** under **Social and external providers**, map `email` and `name`, and associate it with the App Client.
2. **End-to-End Auth Flow:** Browser redirects via Cognito/Google → receives authorization `code` at `/callback` → sends `code`, `redirectUri`, and PKCE `codeVerifier` to **`POST /api/auth/google`** → calls **`POST /api/auth/sync`** to synchronize the user's local `learner/admin` role and `ACTIVE/BLOCKED` status in RDS.

{{< workshop-image file="5.4.3-google-provider.png" alt="Configured Google identity provider in Cognito" caption="Figure 5.4.3.2. Google identity provider configuration and attribute mapping in Cognito." >}}
