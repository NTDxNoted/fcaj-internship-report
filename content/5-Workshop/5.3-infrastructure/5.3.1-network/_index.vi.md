---
title: "VPC, Subnets, Định tuyến & Security Group"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
translationKey: "workshop-5-3-1"
---

### 1. Cấu hình VPC & Phân tách Subnet (`alphabet-lab-vpc`)

Hệ thống sử dụng VPC **`alphabet-lab-vpc`** với dải CIDR **`10.20.0.0/16`** tại `us-east-1`:
1. **Public Subnet (`10.20.1.0/24` — `us-east-1a`):** Đặt máy chủ ứng dụng EC2, gắn Internet Gateway để nhận request API từ CloudFront và gọi ra các dịch vụ AWS/ngoài.
2. **Private DB Subnets (`10.20.11.0/24` ở `us-east-1a` & `10.20.13.0/24` ở AZ thứ hai):** Phục vụ `alphabet-lab-rds-subnet-group` cho RDS Single-AZ; không có route ra Internet Gateway và không tốn phí NAT Gateway.

{{< workshop-image file="5.3.1-vpc-map.png" alt="VPC alphabet-lab-vpc và các subnet triển khai" caption="Hình 5.3.1.1. Cấu trúc VPC alphabet-lab-vpc (10.20.0.0/16) và 3 subnet đang sử dụng." >}}

---

### 2. Bảng định tuyến (Route Tables)

* **Public Route Table:** Định tuyến nội bộ `10.20.0.0/16 → local`, `0.0.0.0/0 → igw-...` (Internet Gateway), và kết nối nội bộ tới Amazon S3 qua **VPC Endpoint (S3 Gateway — `$0,00`)** không phát sinh phí NAT Gateway.
* **Private DB Route Table:** Chỉ giữ tuyến nội bộ `10.20.0.0/16 → local`, đảm bảo cơ sở dữ liệu hoàn toàn cô lập khỏi Internet công cộng.

{{< workshop-image file="5.3.1-routes.png" alt="Bảng định tuyến của public subnet và private DB subnets" caption="Hình 5.3.1.2. Cấu hình Route Tables cho public subnet và private DB subnets." >}}

---

### 3. Cấu hình Security Groups

| Security Group | Inbound Rules | Mục đích & Ghi chú bảo mật |
| --- | --- | --- |
| **Backend EC2 SG** | `TCP 8080` từ `0.0.0.0/0` *(cứng hóa: Prefix List CloudFront)*; **không mở SSH `22`** | Phục vụ lưu lượng API origin; quản trị viên truy cập máy chủ thuần qua **SSM Session Manager**. |
| **RDS Database SG** | `TCP 5432` chỉ từ **Backend EC2 SG** | Ngăn chặn mọi kết nối cơ sở dữ liệu không xuất phát từ máy chủ ứng dụng. |

{{< workshop-image file="5.3.1-security-groups.png" alt="Inbound rules thực tế của Backend SG và RDS SG" caption="Hình 5.3.1.3. Inbound rules của Security Group máy chủ Backend và RDS PostgreSQL." >}}

---

### 4. Cấu hình Amazon S3 Gateway VPC Endpoint

Dự án tạo **S3 Gateway VPC Endpoint** (**`alphabet-lab-s3-gateway`**, `vpce-01b53ae0f9f90ca02`, `com.amazonaws.us-east-1.s3`, loại `Gateway`, miễn phí **`$0,00/tháng`**) gắn trực tiếp vào **`alphabet-lab-public-rt`** trong `alphabet-lab-vpc`. Nhờ đó toàn bộ lưu lượng từ EC2 đẩy ảnh và file MP3 lên S3 đi trên mạng nội bộ AWS mà không ra Internet công cộng hay tốn phí NAT Gateway.

{{< workshop-image file="5.3.1-s3-vpc-endpoint.png" alt="S3 Gateway VPC Endpoint gắn vào alphabet-lab-vpc" caption="Hình 5.3.1.4. Amazon S3 Gateway VPC Endpoint (alphabet-lab-s3-gateway — Available) gắn với VPC alphabet-lab-vpc." >}}
