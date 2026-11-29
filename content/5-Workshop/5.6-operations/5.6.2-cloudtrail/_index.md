---
title: "CloudTrail: Event History & S3 Trail"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
translationKey: "workshop-5-6-2"
---

### 1. Management-Event Lookup via CloudTrail Event History

The project uses **AWS CloudTrail** across two complementary capabilities:
1. **Event history:** Regional lookup of AWS administrative *Management events* across the **most recent 90 days**.
2. **Persistent S3 Trail Archival:** Automated delivery of audit log files into a dedicated S3 log bucket.

{{< workshop-image file="5.6.2-event-history.png" alt="CloudTrail Event history administrative lookup" caption="Figure 5.6.2.1. Administrative management-event lookup in CloudTrail Event history." >}}

---

### 2. `alphabetuniverse-audit-trail` Delivery to S3

Trail **`alphabetuniverse-audit-trail`** captures both **Management events** and **S3 Data events** for the two application media prefixes (`topic-images/` and `vocabulary-audio/`), delivering compressed log objects into **`aws-cloudtrail-logs-...`** (separate from application-level Admin configuration audits stored in RDS `game_config_audits`).

{{< workshop-image file="5.6.2-trail-s3.png" alt="alphabetuniverse-audit-trail settings and delivered S3 log objects" caption="Figure 5.6.2.2. alphabetuniverse-audit-trail configuration and delivered audit log objects in S3." >}}
