---
title: "CloudFront HTTPS & Phạm vi AWS WAF"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
translationKey: "workshop-5-5-2"
---

### 1. Cấu hình Origin cho CloudFront Distribution (`SignLy`)

Để trình duyệt trên HTTPS gọi API không gặp lỗi **Mixed Content**, tạo CloudFront Distribution **`SignLy`** (`dbnmkfeh4hw8u.cloudfront.net`) trỏ về Public DNS của EC2 với giao thức Origin **`HTTP only`**, cổng **`8080`** và tăng `Response timeout` lên `60s`.

{{< workshop-image file="5.5.2-origin.png" alt="Cấu hình Origin HTTP:8080 của CloudFront Distribution SignLy" caption="Hình 5.5.2.1. Cấu hình Origin kết nối về máy chủ EC2 cổng HTTP 8080 trên CloudFront." >}}

---

### 2. Cấu hình Cache Behavior cho Dynamic API

* **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
* **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
* **Cache policy:** **`CachingDisabled`** — tuyệt đối không lưu đệm phản hồi nghiệp vụ cá nhân của người học tại Edge.
* **Origin request policy:** **`AllViewer`** *(hoặc `AllViewerExceptHostHeader`)* — chuyển tiếp đầy đủ `Authorization` (JWT), `Origin` (CORS) và query parameters về Spring Boot.

{{< workshop-image file="5.5.2-behavior.png" alt="Cấu hình Behavior CachingDisabled và AllViewer trên CloudFront" caption="Hình 5.5.2.2. Cấu hình Behavior API tắt bộ nhớ đệm (CachingDisabled) trên CloudFront." >}}

---

### 3. Liên kết AWS WAF ở chế độ `Monitor / Count`

Một **AWS WAF Web ACL** (scope Global / CloudFront) được gắn trực tiếp vào Distribution `SignLy` với các quy tắc đang đặt ở chế độ **`Monitor / Count`** nhằm quan sát đặc tính lưu lượng thực tế trước khi bật chặn cứng. *(Lưu ý phạm vi hiện tại: WAF giám sát mọi request đi qua CloudFront; các kết nối gọi thẳng vào cổng `8080` của EC2 sẽ được đóng kín khi chuyển Inbound SG sang CloudFront Managed Prefix List).*

{{< workshop-image file="5.5.2-waf.png" alt="Liên kết AWS WAF với CloudFront ở chế độ Monitor/Count" caption="Hình 5.5.2.3. Liên kết AWS WAF Web ACL với CloudFront Distribution và trạng thái Monitor/Count." >}}
