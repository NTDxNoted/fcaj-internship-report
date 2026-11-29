---
title: "Cấu hình Sao lưu RDS & Bản sao hiện có"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
translationKey: "workshop-5-6-3"
---

### 1. Chính sách sao lưu tự động & Chống xóa nhầm trên RDS

Cơ sở dữ liệu **`alphabet-lab-postgres`** được bật **Automated backups** với chu kỳ lưu giữ **`1 ngày`** (tối ưu dung lượng không vượt hạn mức miễn phí), mã hóa ổ đĩa lưu trữ và bật **`Deletion protection`** nhằm ngăn thao tác xóa nhầm instance trong quá trình vận hành.

{{< workshop-image file="5.6.3-backup-settings.png" alt="Cấu hình Automated backup retention 1 ngày và Deletion protection trên RDS" caption="Hình 5.6.3.1. Cấu hình backup retention 1 ngày và Deletion protection trên alphabet-lab-postgres." >}}

---

### 2. Danh sách bản sao lưu hiện có & Bản xuất SQL độc lập

Ngoài các bản **Automated backups** do RDS quản lý tự động, nhóm duy trì thêm tệp sao lưu logic (`wordmotion_backup.sql`) phục vụ đối chiếu toàn vẹn cấu trúc bảng, khóa ngoại và dữ liệu khi chuyển đổi môi trường. *(Ghi chú phạm vi: Ảnh cấu hình và danh sách backup xác nhận chính sách sao lưu đang hoạt động; kết quả diễn tập khôi phục sang instance mới chỉ được ghi nhận riêng khi thực hiện bài kiểm tra restore).*

{{< workshop-image file="5.6.3-available-backups.png" alt="Danh sách bản sao lưu tự động trên Amazon RDS" caption="Hình 5.6.3.2. Danh sách các bản sao lưu khả dụng trên Amazon RDS." >}}
