---
title: "Giám sát CloudWatch & Cảnh báo SNS"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
translationKey: "workshop-5-6-1"
---

### 1. Cấu hình CloudWatch Agent, 3 Alarms EC2 & SNS Topic (`AU-LAB-EC2-Alerts`)

Bên cạnh chỉ số CPU mặc định và các metric riêng của RDS, **CloudWatch Agent** trên `alphabet-lab-backend-ec2` thu thập chỉ số bộ nhớ (**`mem_used_percent`**) và dung lượng đĩa (**`disk_used_percent`**). Ba cảnh báo được cấu hình nối trực tiếp tới SNS Topic **`AU-LAB-EC2-Alerts`** (có đăng ký email đã `Confirmed`):

| Tên CloudWatch Alarm | Chỉ số theo dõi | Ngưỡng kích hoạt | Hành động |
| --- | --- | --- | --- |
| **`AU-LAB-EC2-CPU-High`** | `CPUUtilization` | `> 80%` | Gửi thông báo tới `AU-LAB-EC2-Alerts` |
| **`AU-LAB-EC2-RAM-High`** | `mem_used_percent` | `> 85%` | Gửi thông báo tới `AU-LAB-EC2-Alerts` |
| **`AU-LAB-EC2-Disk-High`** | `disk_used_percent` | `> 80%` | Gửi thông báo tới `AU-LAB-EC2-Alerts` |

{{< workshop-image file="5.6.1-sns.png" alt="SNS topic AU-LAB-EC2-Alerts và email subscription đã xác nhận" caption="Hình 5.6.1.1. SNS Topic AU-LAB-EC2-Alerts với đăng ký nhận email đã Confirmed." >}}

---

### 2. Lịch sử kích hoạt Alarm & Minh chứng nhận Email cảnh báo

Chuỗi **`Metric → CloudWatch Alarm → SNS → Email`** đã được ghi nhận hoạt động thực tế trong lịch sử vận hành (tiêu biểu là đợt cảnh báo CPU/RAM ngày **`19/11/2026`**), cho phép đội ngũ vận hành đối chiếu khớp thời điểm trên Console với thư cảnh báo nhận được.

{{< workshop-image file="5.6.1-alarms.png" alt="Danh sách 3 alarm EC2 và lịch sử gửi thông báo qua SNS" caption="Hình 5.6.1.2. Cấu hình 3 alarm EC2 và lịch sử kích hoạt gửi thông báo qua SNS." >}}

{{< workshop-image file="5.6.1-email.png" alt="Email cảnh báo CloudWatch nhận được qua SNS" caption="Hình 5.6.1.3. Minh chứng email cảnh báo vận hành nhận được từ hệ thống SNS." >}}
