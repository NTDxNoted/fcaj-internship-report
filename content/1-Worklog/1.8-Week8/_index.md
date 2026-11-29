---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Continue **End-to-End Project Implementation — Part 2**: finish the learning progression, game session, streak/leaderboard, and Admin modules in the **Spring Boot Backend**.
* Attend **Event 3 — CTO Fireside Sharing Session (Dr. Werner Vogels)** on `02/11/2026` at the AWS Vietnam Office HCMC.
* Initialize the **Signly Frontend (`TypeScript + CSS + Vite`)**, establish the *Tactile 3D* design system, and wire **Amazon Cognito + Google OAuth2 PKCE** sign-in end-to-end.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Attend Event 3 — CTO Fireside Sharing Session (Dr. Werner Vogels)** at AWS HCMC Office <br> - Implement Backend `learning`, `progress`, and `game` modules: <br>&emsp; + Deliver sequential 5-word study batches (`furthestPosition`, `reviewUnlocked`) <br>&emsp; + Handle `FREE_PLAY`, `CHECKPOINT`, and `REVIEW` session lifecycle and word-attempt scoring | 02/11/2026 | 02/11/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) <br> <https://docs.spring.io/spring-data/jpa/reference/> |
| Tue | - *(Work session at AWS Office)* Implement Backend `streak`, `leaderboard`, and `admin` modules: <br>&emsp; + Compute daily streaks, weekly rankings (`weekly_scores`), audited game config updates, and **Cognito** user lock/unlock (`AdminDisableUser`) | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminDisableUser.html> |
| Wed | - **Mid-week Rest Day (Off):** Take Wednesday off after completing all Backend REST endpoints | 04/11/2026 | 04/11/2026 | - |
| Thu | - Scaffold the **Signly Frontend** (`React 19 + TypeScript + Vite`), set up *Tactile 3D* design tokens, and configure `apiClient` (Bearer token injection and `401` refresh-lock handling) | 05/11/2026 | 05/11/2026 | <https://vite.dev/guide/> <br> <https://tanstack.com/query/latest/docs/framework/react/overview> |
| Fri | - **Frontend Auth & FE-BE Connectivity Check:** <br>&emsp; + Build Register, OTP Verify, Login, Forgot Password, and **Google OAuth2 + PKCE (`S256`)** `/callback` screens <br>&emsp; + Verify end-to-end browser login and profile sync with the Spring Boot Backend | 06/11/2026 | 06/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html> |
| Sat - Sun | - **Weekend Off:** Rest ahead of building the vocabulary learning UI and MediaPipe hand-gesture game | 07/11/2026 | 08/11/2026 | - |

### Week 8 Achievements:

* Completed 100% of **Signly's Spring Boot Backend** endpoints across all 12 domain packages.
* Built the **Signly Frontend** foundation and verified full **Amazon Cognito + Google OAuth2 PKCE** sign-in and session synchronization.
