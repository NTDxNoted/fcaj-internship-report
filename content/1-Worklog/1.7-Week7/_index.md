---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Kick off **End-to-End Project Implementation — Part 1**: design the 13-table PostgreSQL relational schema (on Supabase) and scaffold the **Spring Boot (Java 21) Backend** for **Signly (Alphabet Universe)**.
* Implement and wire core AWS integrations in the Backend: **Amazon Cognito** (JWKS token validation), **Amazon Polly** (English MP3 speech synthesis), and **Amazon S3** (private media uploads & Presigned URLs).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Design and initialize 13 relational tables in **PostgreSQL (Supabase)** (`users, topics, vocabularies, user_vocabulary_progress, game_sessions, weekly_scores...`) <br> - Configure the **Amazon Cognito User Pool** and `AlphabetUniverse` App Client in `us-east-1` | 26/10/2026 | 26/10/2026 | <https://www.postgresql.org/docs/current/ddl.html> <br> <https://docs.aws.amazon.com/cognito/latest/developerguide/getting-started-user-pools-application.html> |
| Tue | - Initialize the **Spring Boot Backend** connected to PostgreSQL over JDBC TLS (`:5432`) <br> - Implement `auth`, `security`, and `user` modules with Cognito **JWKS** verification, email OTP registration, login, and `/api/v1/auth/sync` | 27/10/2026 | 27/10/2026 | <https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html> |
| Wed | - *(Work session at AWS Office)* Build `topic` and `vocabulary` CRUD modules and integrate **Merriam-Webster Dictionary API** over HTTPS for automatic IPA phonetic lookup | 28/10/2026 | 28/10/2026 | <https://dictionaryapi.com/> |
| Thu | - Implement the `storage` module with **AWS SDK for Java v2**: <br>&emsp; + Call **Amazon Polly** (`SynthesizeSpeech`) to generate English MP3 pronunciations <br>&emsp; + Upload topic covers (`topic-images/*`) and audio (`vocabulary-audio/*`) to **Amazon S3** and generate **Presigned GET URLs** | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3.html> <br> <https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-polly.html> |
| Fri | - **Code Review & Early Backend API Verification:** <br>&emsp; + Test Register -> OTP -> Create Vocabulary -> Polly MP3 -> S3 Presigned URL playback in Postman <br>&emsp; + Standardize global exception handling (`common`) and role guards | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| Sat - Sun | - **Weekend Off:** Rest after completing the first week of project implementation | 31/10/2026 | 01/11/2026 | - |

### Week 7 Achievements:

* Established the 13-table PostgreSQL database and core **Spring Boot Backend** integrated with **Amazon Cognito**, **Amazon Polly**, **Amazon S3**, and **Merriam-Webster**.
* Automated English vocabulary creation with IPA phonetics and private S3-backed MP3 pronunciations.
