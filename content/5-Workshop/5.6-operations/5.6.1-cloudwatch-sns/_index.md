---
title: "CloudWatch Monitoring & SNS Alerts"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
translationKey: "workshop-5-6-1"
---

### 1. CloudWatch Agent Metrics, EC2 Alarms & SNS Topic (`AU-LAB-EC2-Alerts`)

Alongside standard EC2 CPU and native RDS metrics, the **CloudWatch Agent** on `alphabet-lab-backend-ec2` reports **`mem_used_percent`** and **`disk_used_percent`**. Three alarms route notifications to SNS Topic **`AU-LAB-EC2-Alerts`** (with a `Confirmed` email subscription):

| CloudWatch Alarm | Monitored Metric | Threshold | Action |
| --- | --- | --- | --- |
| **`AU-LAB-EC2-CPU-High`** | `CPUUtilization` | `> 80%` | Notify `AU-LAB-EC2-Alerts` |
| **`AU-LAB-EC2-RAM-High`** | `mem_used_percent` | `> 85%` | Notify `AU-LAB-EC2-Alerts` |
| **`AU-LAB-EC2-Disk-High`** | `disk_used_percent` | `> 80%` | Notify `AU-LAB-EC2-Alerts` |

{{< workshop-image file="5.6.1-sns.png" alt="SNS topic AU-LAB-EC2-Alerts and confirmed email subscription" caption="Figure 5.6.1.1. SNS Topic AU-LAB-EC2-Alerts and its confirmed email subscription." >}}

---

### 2. Recorded Alarm History & Delivered Alert Email

The end-to-end **`Metric → Alarm → SNS → Email`** pipeline is verified against real operational history (including CPU/RAM alert transitions recorded on **`19 November 2026`**) matched directly with delivered notification emails.

{{< workshop-image file="5.6.1-alarms.png" alt="EC2 CloudWatch alarms and SNS action history" caption="Figure 5.6.1.2. Configured EC2 alarms and recorded SNS notification history." >}}

{{< workshop-image file="5.6.1-email.png" alt="Delivered CloudWatch alarm email via SNS" caption="Figure 5.6.1.3. Delivered alarm notification email received by the operations team." >}}
