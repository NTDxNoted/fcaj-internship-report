---
title: "CloudFront HTTPS & AWS WAF Scope"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
translationKey: "workshop-5-5-2"
---

### 1. CloudFront Distribution Origin (`SignLy`)

To eliminate browser **Mixed Content** errors, create CloudFront Distribution **`SignLy`** (`dbnmkfeh4hw8u.cloudfront.net`) pointing to the EC2 Public DNS over **`HTTP only`** on port **`8080`** with a `60s` response timeout.

{{< workshop-image file="5.5.2-origin.png" alt="CloudFront API origin configuration over HTTP:8080" caption="Figure 5.5.2.1. CloudFront custom origin forwarding to EC2 over HTTP port 8080." >}}

---

### 2. Dynamic API Cache Behavior

* **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
* **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
* **Cache policy:** **`CachingDisabled`** — guarantees personalized learner data is never cached at the edge.
* **Origin request policy:** **`AllViewer`** *(or `AllViewerExceptHostHeader`)* — forwards `Authorization` JWTs, `Origin` CORS headers, and query strings to Spring Boot.

{{< workshop-image file="5.5.2-behavior.png" alt="CloudFront API behavior with CachingDisabled" caption="Figure 5.5.2.2. CloudFront API behavior configured with CachingDisabled and AllViewer forwarding." >}}

---

### 3. AWS WAF Association (`Monitor / Count` Mode)

A Global **AWS WAF Web ACL** is associated with the `SignLy` distribution in **`Monitor / Count`** mode to inspect live API traffic safely prior to enforcing block actions. *(Scope note: WAF inspects requests traversing CloudFront; direct port `8080` traffic remains outside WAF until the EC2 Security Group is locked to the CloudFront Managed Prefix List).*

{{< workshop-image file="5.5.2-waf.png" alt="AWS WAF Web ACL associated with CloudFront in Monitor/Count mode" caption="Figure 5.5.2.3. AWS WAF Web ACL association and Monitor/Count rule configuration." >}}
