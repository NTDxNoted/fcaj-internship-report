---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Grasp AWS Global Infrastructure (*Regions, Availability Zones, Edge Locations*), the Shared Responsibility Model, and the 6 pillars of the **AWS Well-Architected Framework**.
* Spend 3 unhurried days studying our first core service — **AWS IAM** — followed by a dedicated Friday review session and the weekend off.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Cloud Architecture Foundations:** Study introductory modules of *AWS Cloud Practitioner Essentials* <br>&emsp; + Distinguish **Regions**, **Availability Zones (AZs)**, and **Edge Locations** <br>&emsp; + Study the **Shared Responsibility Model** and the 6 pillars of the **AWS Well-Architected Framework** | 21/09/2026 | 21/09/2026 | <https://explore.skillbuilder.aws/learn/courses/134/aws-cloud-practitioner-essentials> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| Tue | - **Core Service 1 — AWS IAM (Day 1/3) *(Study session at AWS Office)*:** <br>&emsp; + Learn *Principals, IAM Users, User Groups*, Password Policies, and *Least Privilege* <br>&emsp; + Create a dedicated IAM User for everyday administration instead of using Root | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| Wed | - **Core Service 1 — AWS IAM (Day 2/3):** <br>&emsp; + Study JSON **IAM Policies** (`Version, Statement, Effect, Action, Resource, Condition`) <br>&emsp; + Compare *Managed* vs. *Inline Policies* and understand how `Explicit Deny` overrides any `Allow` | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html> |
| Thu | - **Core Service 1 — AWS IAM (Day 3/3):** <br>&emsp; + Deep dive into **IAM Roles** and **Instance Profiles** <br>&emsp; + Distinguish **Trust Policy** (*who can assume a role*) from **Permission Policy** (*what actions the role can perform*) to avoid hardcoding AWS keys | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html> |
| Fri | - **Weekly Review & Consolidation Day:** <br>&emsp; + Summarize the 5 core IAM takeaways and review Authentication vs. Authorization <br>&emsp; + Clean up temporary test policies created during practice | 25/09/2026 | 25/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Sat | - **Attend Event 1:** Learn how an internal **Claude-powered AI Chatbot** triages cross-department bug reports and drafts developer cases, covering *Context setup, Memory, Response Guardrails*, and *Access Control* | 26/09/2026 | 26/09/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |
| Sun | - **Weekend Off:** Rest and recharge on Sunday | 27/09/2026 | 27/09/2026 | - |

### Week 2 Achievements:

* Built an architectural mindset grounded in the **AWS Well-Architected Framework** (especially Security and Cost Optimization).
* Mastered **AWS IAM** policies, roles, and temporary credential delegation via Instance Profiles.
