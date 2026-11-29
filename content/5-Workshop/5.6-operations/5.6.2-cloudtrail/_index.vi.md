---
title: "CloudTrail: Event History & Trail S3"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
translationKey: "workshop-5-6-2"
---

### 1. Tra cứu Management Events qua CloudTrail Event History

Nhóm khai thác **AWS CloudTrail** theo hai nhánh bổ trợ nhau:
1. **Event history:** Tra cứu nhanh các thao tác quản trị AWS (*Management events*) trong vòng **90 ngày gần nhất** theo từng Region để kiểm tra lịch sử thay đổi hạ tầng.
2. **Trail kiểm toán lưu trữ dài hạn:** Chuyển tiếp tệp nhật ký nén sang bucket S3 chuyên biệt.

{{< workshop-image file="5.6.2-event-history.png" alt="Tra cứu hoạt động quản trị trên CloudTrail Event history" caption="Hình 5.6.2.1. Tra cứu các management events thực tế trên CloudTrail Event history." >}}

---

### 2. Cấu hình Trail `alphabetuniverse-audit-trail` lưu log vào S3

Trail **`alphabetuniverse-audit-trail`** được cấu hình ghi nhận cả **Management events** lẫn **S3 Data events** cho hai prefix media (`topic-images/` và `vocabulary-audio/`), đồng thời tự động giao các tệp log kiểm toán vào bucket **`aws-cloudtrail-logs-...`** (tách biệt hoàn toàn với bucket media ứng dụng; lịch sử Admin thay đổi cấu hình game thuộc phạm vi bảng `game_config_audits` trong RDS).

{{< workshop-image file="5.6.2-trail-s3.png" alt="Cấu hình Trail alphabetuniverse-audit-trail và các tệp log trong S3" caption="Hình 5.6.2.2. Trail alphabetuniverse-audit-trail và các tệp nhật ký kiểm toán được lưu vào bucket S3." >}}
