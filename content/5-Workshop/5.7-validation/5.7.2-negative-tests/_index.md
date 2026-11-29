---
title: "Error, Auth Testing & Troubleshooting"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
translationKey: "workshop-5-7-2"
---

### 1. Authentication, Authorization & Input Validation Matrix

```powershell
# Verify 401 rejection on protected endpoints without a Bearer JWT
curl.exe -4 -i https://dbnmkfeh4hw8u.cloudfront.net/api/topics

# Verify CORS Preflight OPTIONS for the Amplify frontend origin
curl.exe -4 -i -X OPTIONS https://dbnmkfeh4hw8u.cloudfront.net/api/auth/login `
  -H "Origin: https://main.d3ffvw6ykpsyix.amplifyapp.com" `
  -H "Access-Control-Request-Method: POST"
```

| Verification Scenario | API Contract Outcome |
| --- | --- |
| Protected API called with missing or invalid Bearer JWT | **`401 Unauthorized`** |
| `learner` account calling an `admin`-restricted endpoint | **`403 Forbidden`** |
| Locally `BLOCKED` account invoking business endpoints | **`403 Forbidden`** |
| Malformed payload or missing required fields | **`400 Bad Request`** |
| Accessing another user's session or missing resource | Access denied with zero cross-user data disclosure |

---

### 2. Recorded `401 Unauthorized` & `403 Forbidden` Evidence

{{< workshop-image file="5.7.2-unauthorised.png" alt="401 Unauthorized test record for missing/invalid JWT" caption="Figure 5.7.2.1. Recorded 401 Unauthorized response when calling a protected API without a valid JWT." >}}

{{< workshop-image file="5.7.2-forbidden.png" alt="403 Forbidden test record for role restriction or BLOCKED status" caption="Figure 5.7.2.2. Recorded 403 Forbidden response for role-restricted or locally BLOCKED account access." >}}

---

### 3. Deployment Troubleshooting & Lessons Learned

1. **Browser Mixed Content between Amplify (`https://`) and EC2 (`http://:8080`):** Resolved cleanly using the **Amazon CloudFront** HTTPS Reverse Proxy (`CachingDisabled`).
2. **SPA `404` on deep-link refresh or OAuth `/callback`:** Resolved with Amplify's `200 (Rewrite)` rule to `/index.html`.
3. **Cognito Hosted UI Sign-out `400 Bad Request`:** Resolved by aligning `/login` in Cognito *Allowed sign-out URLs*.
4. **Expired 15-minute S3 Presigned Audio URLs:** Resolved via client-side automatic URL refresh during long study sessions.
