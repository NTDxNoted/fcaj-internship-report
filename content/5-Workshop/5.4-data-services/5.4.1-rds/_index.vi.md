---
title: "RDS PostgreSQL & Dữ liệu nghiệp vụ"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
translationKey: "workshop-5-4-1"
---

### 1. Cấu hình Amazon RDS PostgreSQL (`alphabet-lab-postgres`)

1. Tạo **DB Subnet Group** **`alphabet-lab-rds-subnet-group`** trong `alphabet-lab-vpc` bao gồm 2 private subnets ở 2 AZ (`10.20.11.0/24` và `10.20.13.0/24`).
2. Vào **Amazon RDS → Create database → PostgreSQL**, đặt định danh **`alphabet-lab-postgres`**:
   * **Deployment & Class:** `Single-AZ`, **`db.t4g.micro`**, ổ đĩa **`20 GiB gp2`** bật **Storage encryption**.
   * **Connectivity:** Chọn `alphabet-lab-vpc`, **`Public access: No`**, gắn RDS Security Group (chỉ cho phép `TCP 5432` từ Security Group của EC2).
   * **Availability & Protection:** Bật Automated backups (**retention `1 ngày`**) và bật **`Deletion protection`**.

{{< workshop-image file="5.4.1-rds-private.png" alt="Cấu hình RDS PostgreSQL alphabet-lab-postgres riêng tư" caption="Hình 5.4.1.1. Cấu hình RDS alphabet-lab-postgres (db.t4g.micro, Single-AZ, Publicly accessible: No)." >}}

---

### 2. Cấu trúc Schema nghiệp vụ & Khôi phục dữ liệu

Từ máy chủ EC2 trong cùng VPC, kết nối tới endpoint nội bộ của `alphabet-lab-postgres` qua cổng `5432` để khởi tạo cấu trúc bảng và nạp dữ liệu chuẩn (`users`, `topics`, `vocabularies`, `game_sessions`, `session_attempts`, `user_progress`, `weekly_scores`, `game_config_audits`,...):

```bash
# Kiểm tra kết nối và nạp schema/dữ liệu từ EC2 vào RDS nội bộ
psql "host=<RDS_ENDPOINT> port=5432 dbname=postgres user=<DB_USER> sslmode=require" -f wordmotion_backup.sql
```

{{< workshop-image file="5.4.1-schema.png" alt="Schema các bảng nghiệp vụ trên RDS PostgreSQL" caption="Hình 5.4.1.2. Cấu trúc các bảng dữ liệu nghiệp vụ chính của ứng dụng trên RDS PostgreSQL." >}}
