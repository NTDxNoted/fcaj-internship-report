---
title: "Kết quả Triển khai & Bàn giao"
date: 2026-11-26
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
translationKey: "workshop-5-8"
---

### 1. Tổng hợp kết quả triển khai của nhóm

Dự án **Alphabet Universe (Signly)** đã hoàn thành toàn bộ giao diện **TypeScript và CSS**, máy chủ **Java Spring Boot** và 17 luồng tích hợp AWS theo đúng kiến trúc thiết kế:

| Nhóm hạng mục | Kết quả & Minh chứng đã hoàn thiện |
| --- | --- |
| **Sản phẩm & Hợp đồng API** | Màn hình học 5 từ, 3 chế độ game (`CHECKPOINT / FREE_PLAY / REVIEW`), lịch sử, Admin, Audit và Swagger UI (`5.7.1` & `5.7.2`) |
| **Hạ tầng Mạng & Máy chủ** | `alphabet-lab-vpc` (`10.20.0.0/16`), `alphabet-lab-backend-ec2` (`t3.small`, `16 GiB gp3` mã hóa), IAM Role `IMDSv2` và SSM (`5.3.1` – `5.3.3`) |
| **Dữ liệu, Danh tính & Media** | `alphabet-lab-postgres` riêng tư (`db.t4g.micro`), Cognito + Google OAuth2, S3 `wordmotion-topic-images` và Polly `Joanna` (`5.4.1` – `5.4.3`) |
| **Phân phối & Tích hợp CI/CD** | GitHub → Amplify (`english-learn-game-FE`, `ap-southeast-2`) và CloudFront (`SignLy`) + AWS WAF (`Monitor/Count`) (`5.5.1` – `5.5.3`) |
| **Vận hành, Kiểm toán & Sao lưu** | CloudWatch Agent + 3 Alarms → SNS `AU-LAB-EC2-Alerts`, CloudTrail `alphabetuniverse-audit-trail` → S3 và RDS Backup (`5.6.1` – `5.6.3`) |
| **Danh mục Dọn dẹp tài nguyên** | Đã chụp đầy đủ vị trí thao tác xóa của toàn bộ 14 dịch vụ AWS mà không làm gián đoạn hệ thống demo (`5.9`) |

---

### 2. Ghi nhận phạm vi hiện trạng & Hướng mở rộng

* **Phạm vi hiện tại:** Cơ sở dữ liệu RDS vận hành ở chế độ Single-AZ (trong DB Subnet Group phủ 2 AZ); kết nối từ CloudFront về EC2 Origin dùng `HTTP :8080`; AWS WAF đang ở chế độ `Monitor/Count` để quan sát lưu lượng thực tế.
* **Lộ trình nâng cấp tiếp theo:** Khóa chặt Inbound cổng `8080` trên EC2 theo CloudFront Managed Prefix List (hoặc chuyển sang **CloudFront VPC Origins**), bật chế độ chặn quy tắc WAF phù hợp, nâng cấp RDS lên Multi-AZ kèm xoay vòng mật khẩu qua **AWS Secrets Manager**.
