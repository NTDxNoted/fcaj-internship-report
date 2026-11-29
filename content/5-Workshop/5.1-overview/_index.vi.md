---
title: "Tổng quan kiến trúc & Well-Architected"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
translationKey: "workshop-5-1"
---

**Alphabet Universe (Signly)** là ứng dụng web học từ vựng tiếng Anh qua hình ảnh, âm thanh AI và trò chơi sắp xếp chữ cái (hỗ trợ cử chỉ tay webcam MediaPipe và chuột/bàn phím) dành cho hai vai trò **Learner** và **Admin**. Toàn bộ hạ tầng backend, cơ sở dữ liệu và media đặt tại **`us-east-1` (N. Virginia)**; ứng dụng frontend **AWS Amplify** được quản lý tại **`ap-southeast-2` (Sydney)**; **Amazon CloudFront**, **AWS WAF** và **AWS IAM** vận hành ở phạm vi Global.

### 1. Sơ đồ kiến trúc & 17 luồng dữ liệu tích hợp

{{< workshop-image file="5.1-architecture.png" alt="Kiến trúc Alphabet Universe đã triển khai trên AWS" caption="Hình 5.1.1. Kiến trúc Alphabet Universe đã triển khai (17 luồng dữ liệu)." >}}

| Luồng | Thành phần tương tác | Giao thức / Cơ chế | Vai trò kỹ thuật |
| --- | --- | --- | --- |
| **01** | GitHub → AWS Amplify (`ap-southeast-2`) | Git Webhook (HTTPS) | Tự động build giao diện TypeScript và CSS (Vite 8) trên Node 22 khi có commit mới trên nhánh `main`. |
| **02** | AWS Amplify ↔ User | HTTPS + SPA `200 Rewrite` | Phân phối giao diện tĩnh `dist/` và MediaPipe Web Worker cho trình duyệt. |
| **03** | User ↔ Amazon Cognito (`us-east-1`) | HTTPS (OAuth2 + PKCE S256) | Đăng ký/đăng nhập email, liên kết Google OAuth2 và điều hướng về `/callback`. |
| **04** | User → Amazon CloudFront *(+ AWS WAF)* | HTTPS (`TLS 1.3`) | Điểm vào HTTPS cho REST API (kèm WAF ở chế độ `Monitor/Count`), xử lý dứt điểm lỗi Mixed Content. |
| **05** | CloudFront → Internet Gateway → EC2 | HTTP `:8080` (`CachingDisabled`) | Chuyển tiếp method và header (`AllViewer`) tới `alphabet-lab-backend-ec2` tại `Public subnet (10.20.1.0/24)`. |
| **06** | EC2 ↔ Amazon RDS (`alphabet-lab-postgres`) | JDBC TCP `:5432` nội bộ VPC | Đọc/ghi dữ liệu người dùng, học tập, phiên chơi và audit trong `Private subnet (10.20.11.0/24)`. |
| **07** | Amazon EC2 → Amazon Cognito | HTTPS SDK / JWKS | Xác thực chữ ký JWT RS256 và thực thi `AdminDisableUser` / `AdminEnableUser`. |
| **08** | Amazon EC2 → Amazon Polly | AWS SDK (`SynthesizeSpeech`) | Tổng hợp phát âm tiếng Anh giọng `Joanna` (`Standard`, định dạng `MP3`). |
| **09** | Amazon EC2 → Amazon S3 (`wordmotion-topic-images`) | AWS SDK (`PutObject / Presign`) | Lưu ảnh vào `topic-images/`, âm thanh vào `vocabulary-audio/` và ký URL tải hiệu lực `15 phút`. |
| **10** | Amazon S3 → User | HTTPS Presigned GET URL | Trình duyệt tải ảnh và phát MP3 trực tiếp từ S3 riêng tư không đi vòng qua EC2. |
| **11** | AWS IAM ⇢ Amazon EC2 | IMDSv2 Instance Profile | Cấp quyền tạm thời qua `AlphabetUniverseEc2BackendRole`, loại bỏ Access Key tĩnh. |
| **12** | Amazon EC2 → Amazon EBS | NVMe Block Storage (`16 GiB gp3`) | Lưu hệ điều hành, Java 21 Runtime, gói JAR và dữ liệu cục bộ có mã hóa. |
| **13** | AWS Systems Manager ⇢ Amazon EC2 | SSM Session Manager | Quản trị viên truy cập máy chủ từ xa không cần mở cổng SSH `22`. |
| **14** | Amazon EC2 → Amazon CloudWatch | CloudWatch Agent | Thu thập CPU, `mem_used_percent`, `disk_used_percent` và log vận hành. |
| **15** | Amazon CloudWatch → Amazon SNS | Topic `AU-LAB-EC2-Alerts` | Kích hoạt 3 alarm EC2 gửi email cảnh báo tới thành viên vận hành. |
| **16** | AWS CloudTrail ⇢ Amazon S3 (Logs) | Trail `alphabetuniverse-audit-trail` | Ghi nhận management events + S3 media data events và lưu trữ vào bucket `aws-cloudtrail-logs-...`. |
| **17** | Amazon RDS → Amazon CloudWatch | Native RDS Metrics | Theo dõi tình trạng CPU, kết nối và dung lượng trống của `alphabet-lab-postgres`. |

---

### 2. Tuân thủ 6 trụ cột AWS Well-Architected Framework

| Trụ cột | Áp dụng thực tế trong dự án |
| --- | --- |
| **Operational Excellence** | Tự động hóa CI/CD frontend trên **Amplify**, vận hành backend tự phục hồi bằng `systemd` (`alphabet-universe-backend.service`), quản trị tập trung qua **SSM** và kiểm toán kép qua **CloudTrail** + bảng `game_config_audits`. |
| **Security** | Tách mạng ứng dụng và mạng DB riêng tư trong `alphabet-lab-vpc`, bắt buộc `IMDSv2` + **IAM Role**, không mở SSH `22`, mã hóa ổ đĩa EBS/RDS, khóa S3 *Block Public Access* kèm Presigned URL 15 phút. |
| **Reliability** | Bật RDS Automated Backups (`retention 1 ngày`) kèm `Deletion protection`, lưu snapshot câu hỏi/cấu hình theo từng phiên game và thiết lập 3 ngưỡng cảnh báo tài nguyên chủ động qua **CloudWatch + SNS**. |
| **Performance Efficiency** | Xử lý thị giác cử chỉ tay ngay tại client, kết thúc TLS API gần người dùng qua **CloudFront** và phân phối media trực tiếp từ **S3**. |
| **Cost Optimization** | Tái sử dụng MP3 đã tạo bởi **Polly**, tận dụng **CloudFront Always Free Tier** thay ALB và kết nối nội bộ VPC tới RDS không tốn phí NAT Gateway. |
| **Sustainability** | Giảm thiểu tài nguyên tính toán dư thừa nhờ tránh tổng hợp lại âm thanh trùng lặp và không duy trì máy chủ GPU nhàn rỗi. |
