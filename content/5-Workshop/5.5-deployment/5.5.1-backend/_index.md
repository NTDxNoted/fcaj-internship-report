---
title: "Running Spring Boot Backend & systemd"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
translationKey: "workshop-5-5-1"
---

### 1. Packaging & Configuring `alphabet-universe-backend.service`

1. Package the Spring Boot artifact (`./mvnw -DskipTests clean package`) and place runtime environment files on **`alphabet-lab-backend-ec2`** with restricted `chmod 600` permissions.
2. Register **`/etc/systemd/system/alphabet-universe-backend.service`** on port **`8080`** with automatic crash recovery (`Restart=on-failure`):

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

3. Verify service health and startup logs over SSM:

```bash
sudo systemctl status alphabet-universe-backend.service --no-pager
sudo journalctl -u alphabet-universe-backend.service -n 50 --no-pager
```

{{< workshop-image file="5.5.1-service.png" alt="alphabet-universe-backend.service active (running) under systemd" caption="Figure 5.5.1.1. alphabet-universe-backend.service running actively under systemd." >}}

---

### 2. REST API Contract via Swagger / OpenAPI

With the service active, the REST contract (**Auth, User, Learning, Game, Admin** endpoint groups) is served at `/swagger-ui/index.html` and `/v3/api-docs` through the HTTPS API domain.

{{< workshop-image file="5.5.1-swagger.png" alt="Deployed REST API endpoint groups in Swagger UI" caption="Figure 5.5.1.2. Deployed backend API groups displayed in Swagger UI." >}}
