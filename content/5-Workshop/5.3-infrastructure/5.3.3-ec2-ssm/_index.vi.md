---
title: "EC2, EBS & Quản trị bằng SSM"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
translationKey: "workshop-5-3-3"
---

### 1. Khởi tạo máy chủ EC2 (`alphabet-lab-backend-ec2`) & EBS mã hóa

1. Vào **EC2 → Launch instances** tại `us-east-1`, đặt tên **`alphabet-lab-backend-ec2`**.
2. **AMI & Instance type:** Amazon Linux 2023 (`x86_64`), kích cỡ **`t3.small`** (2 vCPU, 2 GiB RAM — đảm bảo JVM Spring Boot + Hibernate không bị tràn bộ nhớ).
3. **Mạng & Bảo mật:** Đặt trong `Public subnet (10.20.1.0/24)` (IP nội bộ ghi nhận **`10.20.1.50`**), gắn Backend Security Group, gắn Instance Profile **`AlphabetUniverseEc2BackendRole`** và bật bắt buộc **`IMDSv2 required`** trong phần *Metadata version*.
4. **Ổ đĩa Root EBS:** **`16 GiB gp3`**, bật **Encryption** để bảo vệ hệ điều hành, gói `.jar` và log cục bộ.

{{< workshop-image file="5.3.3-ec2-ebs.png" alt="Cấu hình EC2 alphabet-lab-backend-ec2 và ổ đĩa EBS gp3 mã hóa" caption="Hình 5.3.3.1. Máy chủ EC2 alphabet-lab-backend-ec2 (t3.small) và ổ đĩa EBS 16 GiB gp3 mã hóa." >}}

---

### 2. Quản trị không cần SSH bằng AWS Systems Manager (SSM)

Nhờ SSM Agent cài sẵn trên Amazon Linux 2023 và quyền `AmazonSSMManagedInstanceCore`, nhóm truy cập shell máy chủ trực tiếp qua **AWS Systems Manager → Session Manager** (hoặc **Fleet Manager**) mà không cần mở cổng TCP `22` hay chia sẻ file `.pem`:

```bash
# Cài đặt Amazon Corretto Java 21 và kiểm tra quyền IMDSv2 trong phiên SSM
sudo dnf update -y
sudo dnf install -y java-21-amazon-corretto-headless amazon-cloudwatch-agent
java -version
aws sts get-caller-identity --region us-east-1
```

{{< workshop-image file="5.3.3-ssm-session.png" alt="SSM Managed Node và lịch sử phiên Session Manager" caption="Hình 5.3.3.2. Quản lý node EC2 và lịch sử phiên truy cập trên AWS Systems Manager." >}}
