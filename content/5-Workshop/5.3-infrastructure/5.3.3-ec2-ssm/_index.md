---
title: "EC2, EBS & SSM Management"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
translationKey: "workshop-5-3-3"
---

### 1. Provisioning `alphabet-lab-backend-ec2` & Encrypted EBS

1. In **EC2 → Launch instances** (`us-east-1`), name the server **`alphabet-lab-backend-ec2`**.
2. **AMI & Sizing:** Amazon Linux 2023 (`x86_64`), **`t3.small`** (2 vCPU, 2 GiB RAM — prevents JVM/Hibernate out-of-memory failures).
3. **Network & Identity:** Place in `Public subnet (10.20.1.0/24)` (private IP **`10.20.1.50`**), attach the Backend Security Group, assign **`AlphabetUniverseEc2BackendRole`**, and enforce **`IMDSv2 required`**.
4. **Root Storage:** **`16 GiB gp3`** EBS volume with **Encryption** enabled.

{{< workshop-image file="5.3.3-ec2-ebs.png" alt="alphabet-lab-backend-ec2 details and encrypted 16 GiB gp3 EBS volume" caption="Figure 5.3.3.1. EC2 instance alphabet-lab-backend-ec2 (t3.small) and encrypted 16 GiB gp3 root volume." >}}

---

### 2. Keyless Administration via AWS Systems Manager (SSM)

Backed by SSM Agent and `AmazonSSMManagedInstanceCore`, operators administer the server over **Systems Manager → Session Manager** without opening SSH port `22` or distributing `.pem` keys:

```bash
# Install Corretto Java 21 & CloudWatch Agent and verify IMDSv2 role identity
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless amazon-cloudwatch-agent
java -version
aws sts get-caller-identity --region us-east-1
```

{{< workshop-image file="5.3.3-ssm-session.png" alt="SSM Managed Node and Session Manager history" caption="Figure 5.3.3.2. Managed EC2 node and recorded Session Manager administration history." >}}
