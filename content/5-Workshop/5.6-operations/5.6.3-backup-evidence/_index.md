---
title: "RDS Backup Settings & Available Copies"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
translationKey: "workshop-5-6-3"
---

### 1. Automated Backup Retention & Deletion Protection

Database **`alphabet-lab-postgres`** runs with **Automated backups** set to a **`1-day` retention period** (staying within free backup storage allowances), encrypted storage, and **`Deletion protection`** enabled to guard against accidental termination.

{{< workshop-image file="5.6.3-backup-settings.png" alt="RDS 1-day automated backup retention and Deletion protection" caption="Figure 5.6.3.1. Configured 1-day backup retention and Deletion protection on alphabet-lab-postgres." >}}

---

### 2. Available Backups & Logical SQL Export

Alongside RDS-managed **Automated backups**, the team maintains a verified logical SQL export (`wordmotion_backup.sql`) preserving tables, foreign keys, and sequences across migrations. *(Scope note: Backup settings and available backup records establish active backup retention, distinct from a full point-in-time restore drill).*

{{< workshop-image file="5.6.3-available-backups.png" alt="Available automated backup copies in Amazon RDS" caption="Figure 5.6.3.2. Recorded automated backups available in Amazon RDS." >}}
