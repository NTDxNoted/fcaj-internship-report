---
title: "Backend Spring Boot & systemd"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
translationKey: "workshop-5-5-1"
---

### 1. Đóng gói & Cấu hình dịch vụ `alphabet-universe-backend.service`

1. Build gói `.jar` từ mã nguồn Spring Boot (`./mvnw -DskipTests clean package`), đặt file thực thi và tệp biến môi trường tách rời mã nguồn trên **`alphabet-lab-backend-ec2`** (khóa quyền `chmod 600` cho tệp chứa thông tin kết nối RDS/Cognito/Merriam-Webster).
2. Cấu hình unit **`/etc/systemd/system/alphabet-universe-backend.service`** lắng nghe cổng **`8080`** với cơ chế tự khởi động lại khi gặp sự cố (`Restart=on-failure`):

```ini
[Unit]
Description=Alphabet Universe Spring Boot Backend
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/var/lib/alphabet
EnvironmentFile=/etc/alphabet/backend.env
ExecStart=/usr/bin/java -Xms128m -Xmx768m -Duser.timezone=UTC -jar /opt/alphabet/backend.jar --spring.config.location=file:/etc/alphabet/application-ec2.properties
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

3. Kiểm tra trạng thái tiến trình và nhật ký khởi động qua phiên SSM:

```bash
sudo systemctl status alphabet-universe-backend.service --no-pager
sudo journalctl -u alphabet-universe-backend.service -n 50 --no-pager
```

{{< workshop-image file="5.5.1-service.png" alt="Tiến trình alphabet-universe-backend.service đang active (running)" caption="Hình 5.5.1.1. Dịch vụ alphabet-universe-backend.service hoạt động ổn định dưới sự quản lý của systemd." >}}

---

### 2. Hợp đồng REST API qua Swagger / OpenAPI

Khi backend hoạt động, tài liệu đặc tả các nhóm endpoint (**Auth, User, Learning, Game, Admin**) được xuất trực tiếp tại `/swagger-ui/index.html` và `/v3/api-docs` qua domain HTTPS của API.

{{< workshop-image file="5.5.1-swagger.png" alt="Danh mục nhóm REST API trên Swagger UI" caption="Hình 5.5.1.2. Các nhóm REST API của hệ thống trên giao diện Swagger UI." >}}
