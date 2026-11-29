---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Complete **End-to-End Project Implementation — Part 3**: build the 5-Word Learning UI, **Amazon S3** Audio Player, Progress/Leaderboard screens, Admin Portal, and the 60fps **MediaPipe Hands** gesture game screen.
* Implement the custom upward game-mode dropdown and enforce *Learn-before-Play* progression guards (`CHECKPOINT` & `REVIEW`).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Build the Topic Catalog (`TopicListPage`), 5-word study flow (`TopicLearningPage`), and **Amazon S3 Presigned URL** audio player (`VocabularyAudioPlayer`) | 09/11/2026 | 09/11/2026 | <https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| Tue | - *(Work session at AWS Office)* Build `GameSessionPage` with **MediaPipe Hands** running inside a dedicated Web Worker for 60fps webcam pinch-gesture letter dragging (with mouse mode fallback) | 10/11/2026 | 11/11/2026 | <https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker> <br> <https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API> |
| Wed | - Implement Learner Progress, Daily Streaks, Weekly Leaderboard, and `ADMIN` management screens (Topics, Vocabularies, Game Configs, Users) | 11/11/2026 | 11/11/2026 | <https://reactrouter.com/> |
| Thu | - Polish `<select>` mode inputs and build an upward-opening custom listbox in `TopicActionModal` <br> - Enforce progression rules: hide `REVIEW` when `reviewUnlocked === false` and lock `CHECKPOINT` with a notice when `furthestPosition < 5` | 12/11/2026 | 12/11/2026 | <https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/listbox_role> |
| Fri | - **Full-Stack End-to-End Walkthrough Day:** <br>&emsp; + Walk through the complete flow: Admin creates Topic/Words -> Learner studies 5 words -> Unlocks Checkpoint -> Plays hand-gesture game -> Appears on Weekly Leaderboard | 13/11/2026 | 13/11/2026 | <https://react.dev/learn> |
| Sat | - **Attend Event 4 — Taking AI from Prototype to Production (AWS Office HCMC):** <br>&emsp; + Learn practical engineering lessons shared by FCAJ Admins on moving AI systems from *Prototype* to *Production* <br>&emsp; + Review the 5 production pillars (*Model Selection, Security, Reliability, Scalability, Cost Optimization*) directly ahead of Week 10–11 deployment | 14/11/2026 | 14/11/2026 | [Event 4](../../4-eventparticipated/4.4-event4/) |
| Sun | - **Weekend Rest Day (Off):** Rest ahead of Week 10 dedicated to bug hunting, automated testing, and staging checks | 15/11/2026 | 15/11/2026 | - |

### Week 9 Achievements:

* Completed full End-to-End feature implementation of **Signly**, including real-time 60fps **MediaPipe** hand-gesture gameplay and **S3/Polly** pronunciation streaming.
* Synchronized `CHECKPOINT` and `REVIEW` unlock conditions cleanly across Frontend and Backend, and gained production-readiness insights from **Event 4** on `14/11/2026`.
