---
title: "Blog 3"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
translationKey: "blog-3"
---

# AWS WELL-ARCHITECTED FRAMEWORK: FOUNDATION FOR A PROFESSIONAL CLOUD SYSTEM

> **Note:** This post was authored by a team member (**Nguyễn Đình Đạt**), not posted directly by me. The section below is my own summary based on the original community post.

The article introduces the **AWS Well-Architected Framework** as an essential set of cloud design principles distilled from real-world production architectures. The author highlights that launching an EC2 instance or S3 bucket is straightforward, whereas keeping a system reliable, secure, and cost-effective requires a structured mindset.

**Key points to know:**

* The framework consists of **6 pillars**: *Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization*, and *Sustainability*.
* Each pillar pairs with concrete practices — such as **Infrastructure as Code** and **CloudWatch** for operations, and IAM **Least Privilege** plus encryption for security.
* Reliability relies on **Multi-AZ** deployments, **Auto Scaling**, and automated **Backup/Restore** plans; performance and cost efficiency come from right-sizing, caching, **S3 Lifecycle Rules**, and **Reserved Instances** or **Savings Plans**.
* **Sustainability** is the newest pillar, focusing on resource- and energy-efficient cloud workloads.
* **Core takeaway:** Treat the framework as a recurring **checklist** to evaluate your architecture over time rather than a rigid rulebook that must be 100% implemented on day one.

This article is useful whenever you need a shared framework to review an AWS architecture pillar by pillar.

### Post Screenshot

{{< blog-image file="blog3-well-architected.png" alt="Screenshot of Blog 3 on AWS Well-Architected Framework by Nguyễn Đình Đạt" caption="Figure 3.3.1. Team member Nguyễn Đình Đạt's Blog 3 post: AWS Well-Architected Framework." >}}

### Post Link

* **Nguyễn Đình Đạt | Facebook:** [View the original Facebook post](https://www.facebook.com/groups/660548818043427/user/100084999555316?locale=vi_VN)

---

### Detailed Summary (Guide)

#### Summary of "AWS Well-Architected Framework: Foundation for a Professional Cloud System"

This section is written in my own words based on **Nguyễn Đình Đạt**'s post; refer to the link and screenshot above for the original article.

##### Context

The author notes that for beginners, spinning up an EC2 instance or an S3 bucket to get an app running is not too hard. The real challenge is operating a system that stays resilient during traffic spikes, resists security threats, and remains cost-efficient. The **AWS Well-Architected Framework** distills lessons from thousands of real systems into **6 design pillars**.

##### Six Pillars and Practical Actions

* **Operational Excellence:** Automate infrastructure, manage changes systematically, and continuously improve incident response. *In practice:* adopt **Infrastructure as Code** instead of manual clicks, track every change, and use **CloudWatch** for logs, metrics, and early alarms.
* **Security:** Apply defense in depth to reduce risk. *In practice:* grant **Least Privilege** via IAM, encrypt data at rest and in transit, enable **GuardDuty** and **Security Hub** for threat detection, and avoid daily use of the Root Account.
* **Reliability:** Design systems to recover gracefully from failure. *In practice:* deploy across **multiple Availability Zones**, use **Auto Scaling** to adapt dynamically, and automate **Backup and Restore** plans.
* **Performance Efficiency:** Match resources precisely to workload demands for high performance without waste. *In practice:* select the right EC2 family, add caching with **ElastiCache** or **CloudFront**, and consider **Serverless** to reduce operational overhead.
* **Cost Optimization:** Spend efficiently rather than blindly cutting resources. *In practice:* regularly audit and remove idle resources, configure **S3 Lifecycle Rules** to transition infrequent data to **Glacier**, and leverage **Reserved Instances** or **Savings Plans** for steady long-term workloads.
* **Sustainability:** The newest pillar aimed at minimizing environmental impact and maximizing efficiency. *In practice:* optimize application code to consume fewer compute resources, eliminate unused data/assets, and prefer modern energy-efficient processors such as **AWS Graviton**.

##### Key Takeaway

The author advises treating the framework not as an all-or-nothing mandate from day one, but as a **living checklist for periodic architectural reviews** — identifying strengths, uncovering remaining risks, and prioritizing improvements. Good cloud architecture is an ongoing discipline, and each review deepens understanding and leads to better engineering decisions.
