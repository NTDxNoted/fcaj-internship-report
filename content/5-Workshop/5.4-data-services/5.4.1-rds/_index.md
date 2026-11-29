---
title: "RDS PostgreSQL & Application Data"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
translationKey: "workshop-5-4-1"
---

### 1. Provisioning Private RDS PostgreSQL (`alphabet-lab-postgres`)

1. Create DB Subnet Group **`alphabet-lab-rds-subnet-group`** inside `alphabet-lab-vpc` spanning the two private subnets (`10.20.11.0/24` and `10.20.13.0/24`).
2. In **Amazon RDS → Create database → PostgreSQL**, create **`alphabet-lab-postgres`**:
   * **Deployment & Sizing:** `Single-AZ`, **`db.t4g.micro`**, **`20 GiB gp2`** with **Storage encryption** enabled.
   * **Connectivity:** `alphabet-lab-vpc`, **`Public access: No`**, and the RDS Security Group allowing `TCP 5432` solely from the Backend EC2 Security Group.
   * **Protection:** Enable Automated backups (**`1-day` retention**) and **`Deletion protection`**.

{{< workshop-image file="5.4.1-rds-private.png" alt="Private RDS PostgreSQL alphabet-lab-postgres configuration" caption="Figure 5.4.1.1. Private RDS instance alphabet-lab-postgres (db.t4g.micro, Single-AZ, not publicly accessible)." >}}

---

### 2. Relational Schema & Data Seeding

From the EC2 instance inside the VPC, connect over TCP `5432` to load the relational schema (`users`, `topics`, `vocabularies`, `game_sessions`, `session_attempts`, `user_progress`, `weekly_scores`, `game_config_audits`, etc.):

```bash
psql "host=<RDS_ENDPOINT> port=5432 dbname=postgres user=<DB_USER> sslmode=require" -f wordmotion_backup.sql
```

{{< workshop-image file="5.4.1-schema.png" alt="Application database schema on RDS PostgreSQL" caption="Figure 5.4.1.2. Core relational tables and foreign-key relationships in RDS PostgreSQL." >}}
