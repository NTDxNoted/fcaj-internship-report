---
title: "Learner, Admin & RDS Data Evidence"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
translationKey: "workshop-5-7-1"
---

### 1. Topic-Based Vocabulary Learning Screen (Learner)

Learners study structured 5-word batches displaying S3 imagery (`topic-images/`), IPA phonetics, definitions, S3/Polly MP3 pronunciation playback (`vocabulary-audio/`), and real-time study progress.

{{< workshop-image file="5.7.1-learning.png" alt="Deployed Learner vocabulary study screen" caption="Figure 5.7.1.1. Completed Learner study screen showing imagery, audio control, and progress." >}}

---

### 2. Game Modes & Persisted Session History

Learners practice across **`CHECKPOINT`** (5-word assessment with configurable bonus points), **`FREE_PLAY`**, and **`REVIEW`** modes, with full session history (`sessionId`, mode, status, attempts, and score).

{{< workshop-image file="5.7.1-game-history.png" alt="Completed game session and history view" caption="Figure 5.7.1.2. Saved game session details, attempts, and score in the web application." >}}

---

### 3. Cross-Checking Persisted RDS Records

Inspecting **`game_sessions`**, **`session_attempts`**, **`user_progress`**, and **`weekly_scores`** in `alphabet-lab-postgres` for the exact `sessionId` confirms consistent transactional persistence.

{{< workshop-image file="5.7.1-rds-data.png" alt="RDS game_sessions and session_attempts records matching the UI" caption="Figure 5.7.1.3. Persisted RDS PostgreSQL records matching the displayed game session." >}}

---

### 4. Admin Configuration Management & Audit Trail

When an **Admin** updates game parameters, the application records the config key, before/after values, actor, and timestamp in **`game_config_audits`**.

{{< workshop-image file="5.7.1-admin-audit.png" alt="Admin configuration audit history in the web UI" caption="Figure 5.7.1.4. Admin configuration change history in the web management portal." >}}

{{< workshop-image file="5.7.1-admin-audit-db.png" alt="RDS game_config_audits table matching Admin UI change" caption="Figure 5.7.1.5. Matching audit records persisted in the RDS PostgreSQL game_config_audits table." >}}
