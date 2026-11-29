---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Focus on **End-to-End Testing & Comprehensive Bug Fixing** across UI, audio playback, and cloud integration ahead of final Week 11 Production deployment.
* Expand automated Vitest test suites, export a full PostgreSQL backup (`wordmotion_backup.sql`), and run staging checks on AWS to catch and resolve real-world edge cases (*Mixed Content, SPA Rewrites, Cognito Sign-out URLs*).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Check & Fix Game Audio / Camera Gate Bugs:** <br>&emsp; + Fix pronunciation cut-offs across rapid word transitions (`useVocabularyAudio.ts`) and add automatic S3 Presigned `audioUrl` renewal when missing/expired (`vocabularyAudio.ts`) <br>&emsp; + Add a *"Back to Topic List"* button on `CameraPermissionGate` | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| Tue | - **Polish Toast UX & S3 Topic Cover Rendering:** <br>&emsp; + Replace blocking `window.confirm` dialogs with custom **Toast Notifications** in `GameSessionPage` <br>&emsp; + Render Admin-uploaded S3 topic `imageUrl`s on `TopicCard` with automatic icon fallback on load error and rotating pastel palettes | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| Wed | - **Mid-week Rest Day (Off):** Take Wednesday off to stay fresh before comprehensive integration verification | 18/11/2026 | 18/11/2026 | - |
| Thu | - **Automated Unit / Integration Tests & Build Verification:** <br>&emsp; + Write Vitest suites covering progression locks, S3 audio renewal, Toast exit flows, and `TopicCard` image fallbacks <br>&emsp; + Verify zero warnings/errors across `oxlint`, `tsc -b`, `vite build`, and `mvnw package` | 19/11/2026 | 19/11/2026 | <https://vitest.dev/guide/> |
| Fri | - **AWS Staging Verification & Cloud Integration Debugging:** <br>&emsp; + Resolve browser **Mixed Content** blocking by placing **CloudFront** as an HTTPS Reverse Proxy in front of EC2 `:8080`, and configure SPA `200 Rewrite` rules on Amplify <br>&emsp; + Diagnose and fix the Cognito Hosted UI `400 Bad Request` on logout by aligning `Allowed callback URLs` (`/callback`) and `Allowed sign-out URLs` (`/login`) | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html> <br> <https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html> |
| Sat | - Export a complete PostgreSQL `public` schema and data backup (13 tables, 503 `INSERT INTO` rows, 16 foreign keys, 8 indexes, triggers, and sequence `setval`s) into `wordmotion_backup.sql` | 21/11/2026 | 21/11/2026 | <https://www.postgresql.org/docs/current/backup-dump.html> |
| Sun | - **Weekend Off:** Rest on Sunday ahead of Week 11 Production cutover and final project reporting | 22/11/2026 | 22/11/2026 | - |

### Week 10 Achievements:

* Caught and resolved all critical End-to-End integration bugs — spanning rapid audio transitions, S3 presigned URL expiration, Toast UX, browser Mixed Content, and Cognito logout URI mismatches.
* Passed all automated Vitest test suites and secured a clean PostgreSQL database dump (`wordmotion_backup.sql`, ~256 KB across 13 tables).
