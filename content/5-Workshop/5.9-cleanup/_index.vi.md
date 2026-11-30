---
title: "Demo, Chi phí & Dọn dẹp tài nguyên"
date: 2026-11-27
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
translationKey: "workshop-5-9"
---

### 1. Liên kết Sản phẩm Live Demo, Video & Mã nguồn

| Hạng mục bàn giao | Đường dẫn / Thông tin truy cập |
| --- | --- |
| **Live Production Frontend (AWS Amplify)** | <https://main.d3ffvw6ykpsyix.amplifyapp.com> |
| **HTTPS API & Swagger (Amazon CloudFront)** | <https://dbnmkfeh4hw8u.cloudfront.net/swagger-ui/index.html> |
| **OpenAPI JSON Spec** | <https://dbnmkfeh4hw8u.cloudfront.net/v3/api-docs> |
| **GitHub Repository (Tổng hợp FE & BE)** | <https://github.com/NTDxNoted/signly-english-learn-game> |
| **GitHub Repository (Frontend Deploy Amplify)** | <https://github.com/NTDxNoted/english-learn-game-FE> |
| **Video Demo hoạt động đầu cuối (YouTube)** | <https://youtu.be/9OHaWDznOig> |

<div style="position: relative; width: 100%; max-width: 820px; margin: 1.5rem auto; aspect-ratio: 16 / 9; border-radius: 10px; overflow: hidden; box-shadow: 0 6px 20px rgba(0,0,0,0.12);">
  <iframe
    src="https://www.youtube.com/embed/9OHaWDznOig"
    title="Signly (Alphabet Universe) — Video Demo Production trên AWS"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
    loading="lazy">
  </iframe>
</div>

---

### 2. Tổng hợp Dự toán & Tối ưu Chi phí vận hành

* **Tổng dự toán theo AWS Pricing Calculator (730 giờ/tháng, 100% On-Demand):** **`46,37 USD / tháng`** (**`556,44 USD / 12 tháng`**, trả trước **`0,00 USD`**) — đồng bộ 100% với 3 ảnh minh chứng ở **Mục 2 (Bản đề xuất v1.2)**: EC2 `t3.small + 16 GiB EBS` (`16,46 USD`), VPC Public IPv4 (`3,65 USD`), RDS `db.t4g.micro + 20 GiB gp2` (`13,98 USD`), AWS WAF (`8,06 USD`), CloudWatch (`0,60 + 1,40 USD`), Amplify (`1,77 USD`), S3 (`0,19 USD`), Polly (`0,16 USD`), CloudTrail (`0,10 USD`), CloudFront/Cognito/SNS (`0,00 USD`).
* **Giải pháp tối ưu cốt lõi:** Không dùng NAT Gateway (`-$32.85/tháng`), dùng CloudFront thay ALB (`-$16.43/tháng`), cache vĩnh viễn MP3 Polly trên S3 và đặt retention hợp lý cho backup/logs.

---

### 3. Danh mục Clean up Tài nguyên (15 Tài nguyên AWS — Vị trí Thao tác Xóa)

> **Phạm vi thực hiện: CHỈ CHỤP ẢNH VỊ TRÍ XÓA — KHÔNG XÓA TÀI NGUYÊN KHI ĐANG CHẤM ĐIỂM.**  
> Mục này ghi lại chính xác vị trí quản lý và xóa từng tài nguyên của Alphabet Universe để thực hiện sau khi hoàn tất nghiệm thu FCAJ và đã sao lưu dữ liệu cục bộ. Toàn bộ 15 ảnh minh chứng dưới đây chỉ chụp vị trí nút/menu xóa mà **chưa thực thi xóa** nhằm giữ nguyên hệ thống demo.

#### 1. AWS Amplify
* **Tài nguyên:** `english-learn-game-FE` · **Region:** `ap-southeast-2`
* **Đường dẫn:** *Amplify → App → App settings → General settings → Delete app* ([Tài liệu AWS](https://docs.aws.amazon.com/hands-on/latest/deploy-webapp-amplify/module-five.html))

{{< workshop-image file="5.8-cleanup-amplify.png" alt="AWS Amplify: vị trí xóa — chưa thực thi" caption="Hình 5.9.1. AWS Amplify: vị trí xóa — chưa thực thi." >}}

#### 2. Amazon CloudFront
* **Tài nguyên:** Distribution API `SignLy` · **Region:** `Global`
* **Đường dẫn:** *CloudFront → Distributions → Chọn distribution → Disable / Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html))

{{< workshop-image file="5.8-cleanup-cloudfront.png" alt="Amazon CloudFront: vị trí xóa — chưa thực thi" caption="Hình 5.9.2. Amazon CloudFront: vị trí xóa — chưa thực thi." >}}

#### 3. AWS WAF
* **Tài nguyên:** Web ACL gắn CloudFront · **Region:** `Global (CloudFront)`
* **Đường dẫn:** *WAF → Web ACLs → Chọn Web ACL → Disassociate / Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html))

{{< workshop-image file="5.8-cleanup-waf.png" alt="AWS WAF: vị trí xóa — chưa thực thi" caption="Hình 5.9.3. AWS WAF: vị trí xóa — chưa thực thi." >}}

#### 4. Amazon EC2
* **Tài nguyên:** `alphabet-lab-backend-ec2` · **Region:** `us-east-1`
* **Đường dẫn:** *EC2 → Instances → Chọn instance → Instance state → Terminate (delete) instance* ([Tài liệu AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html))

{{< workshop-image file="5.8-cleanup-ec2.png" alt="Amazon EC2: vị trí xóa — chưa thực thi" caption="Hình 5.9.4. Amazon EC2: vị trí xóa — chưa thực thi." >}}

#### 5. Amazon EBS
* **Tài nguyên:** Root volume của EC2 (`16 GiB gp3`) · **Region:** `us-east-1`
* **Đường dẫn:** *EC2 → Volumes → Chọn volume → Actions → Delete volume* ([Tài liệu AWS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html))

{{< workshop-image file="5.8-cleanup-ebs.png" alt="Amazon EBS: vị trí xóa — chưa thực thi" caption="Hình 5.9.5. Amazon EBS: vị trí xóa — chưa thực thi." >}}

#### 6. Amazon RDS for PostgreSQL
* **Tài nguyên:** `alphabet-lab-postgres` · **Region:** `us-east-1`
* **Đường dẫn:** *RDS → Databases → Chọn DB → Tắt Deletion protection (sau nghiệm thu) → Actions → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html))

{{< workshop-image file="5.8-cleanup-rds.png" alt="Amazon RDS: vị trí xóa — chưa thực thi" caption="Hình 5.9.6. Amazon RDS: vị trí xóa — chưa thực thi." >}}

#### 7. Amazon S3 — Bucket Media
* **Tài nguyên:** `wordmotion-topic-images` · **Region:** `us-east-1`
* **Đường dẫn:** *S3 → Buckets → Chọn bucket media → Empty → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html))

{{< workshop-image file="5.8-cleanup-s3-media.png" alt="Amazon S3 — media: vị trí xóa — chưa thực thi" caption="Hình 5.9.7. Amazon S3 — media: vị trí xóa — chưa thực thi." >}}

#### 8. Amazon S3 — Bucket CloudTrail Logs
* **Tài nguyên:** `aws-cloudtrail-logs-...` · **Region:** `us-east-1`
* **Đường dẫn:** *S3 → Buckets → Chọn bucket log → Empty → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html))

{{< workshop-image file="5.8-cleanup-s3-logs.png" alt="Amazon S3 — CloudTrail logs: vị trí xóa — chưa thực thi" caption="Hình 5.9.8. Amazon S3 — CloudTrail logs: vị trí xóa — chưa thực thi." >}}

#### 9. Amazon Cognito
* **Tài nguyên:** User Pool của Alphabet Universe · **Region:** `us-east-1`
* **Đường dẫn:** *Cognito → User pools → Pool dự án → Settings / User pool security → Delete user pool* ([Tài liệu AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html))

{{< workshop-image file="5.8-cleanup-cognito.png" alt="Amazon Cognito: vị trí xóa — chưa thực thi" caption="Hình 5.9.9. Amazon Cognito: vị trí xóa — chưa thực thi." >}}

#### 10. Amazon CloudWatch
* **Tài nguyên:** `AU-LAB-EC2-CPU-High` / `RAM-High` / `Disk-High` · **Region:** `us-east-1`
* **Đường dẫn:** *CloudWatch → Alarms → All alarms → Chọn alarm → Actions → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html))

{{< workshop-image file="5.8-cleanup-cloudwatch.png" alt="Amazon CloudWatch: vị trí xóa — chưa thực thi" caption="Hình 5.9.10. Amazon CloudWatch: vị trí xóa — chưa thực thi." >}}

#### 11. Amazon SNS
* **Tài nguyên:** `AU-LAB-EC2-Alerts` · **Region:** `us-east-1`
* **Đường dẫn:** *SNS → Topics → Chọn topic → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html))

{{< workshop-image file="5.8-cleanup-sns.png" alt="Amazon SNS: vị trí xóa — chưa thực thi" caption="Hình 5.9.11. Amazon SNS: vị trí xóa — chưa thực thi." >}}

#### 12. AWS CloudTrail
* **Tài nguyên:** `alphabetuniverse-audit-trail` · **Region:** `us-east-1`
* **Đường dẫn:** *CloudTrail → Trails → Mở Trail → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html))

{{< workshop-image file="5.8-cleanup-cloudtrail.png" alt="AWS CloudTrail: vị trí xóa — chưa thực thi" caption="Hình 5.9.12. AWS CloudTrail: vị trí xóa — chưa thực thi." >}}

#### 13. AWS IAM
* **Tài nguyên:** `AlphabetUniverseEc2BackendRole` · **Region:** `Global`
* **Đường dẫn:** *IAM → Roles → Tìm và chọn role → Delete* ([Tài liệu AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html))

{{< workshop-image file="5.8-cleanup-iam.png" alt="AWS IAM: vị trí xóa — chưa thực thi" caption="Hình 5.9.13. AWS IAM: vị trí xóa — chưa thực thi." >}}

#### 14. VPC Endpoint (S3 Gateway)
* **Tài nguyên:** `alphabet-lab-s3-gateway` (`vpce-01b53ae0f9f90ca02`, `com.amazonaws.us-east-1.s3`, `alphabet-lab-vpc`) · **Region:** `us-east-1`
* **Đường dẫn:** *VPC → Endpoints → Chọn `alphabet-lab-s3-gateway` → Actions → Delete VPC endpoints* (xóa trước khi xóa VPC) ([Tài liệu AWS](https://docs.aws.amazon.com/vpc/latest/privatelink/delete-endpoint.html))

{{< workshop-image file="5.8-cleanup-vpc-endpoint.png" alt="VPC Endpoint (S3 Gateway): vị trí xóa — chưa thực thi" caption="Hình 5.9.14. VPC Endpoint (S3 Gateway): vị trí xóa — chưa thực thi." >}}

#### 15. Amazon VPC
* **Tài nguyên:** `alphabet-lab-vpc` (`10.20.0.0/16`) · **Region:** `us-east-1`
* **Đường dẫn:** *VPC → Your VPCs → Chọn VPC → Actions → Delete VPC* ([Tài liệu AWS](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html))

{{< workshop-image file="5.8-cleanup-vpc.png" alt="Amazon VPC: vị trí xóa — chưa thực thi" caption="Hình 5.9.15. Amazon VPC: vị trí xóa — chưa thực thi." >}}
