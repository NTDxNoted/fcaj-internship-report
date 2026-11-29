---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Học chậm chắc nhóm dịch vụ Hạ tầng mạng và Máy chủ ảo cốt lõi gồm **Amazon VPC** và **Amazon EC2 + Amazon EBS**.
* Tham gia sự kiện **AWS Cloud & AI Day Vietnam 2026 (HCMC Watch Party)** tại Văn phòng AWS TP.HCM vào ngày 29/09.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Học dịch vụ 2 — Amazon VPC (Ngày 1/2):** <br>&emsp; + Tìm hiểu cách chia dải địa chỉ **CIDR** (`10.20.0.0/16`), tổ chức **Public Subnet** và **Private Subnet** trên các Availability Zone <br>&emsp; + Học vai trò của **Internet Gateway (IGW)** và chi phí phát sinh theo giờ của **NAT Gateway** | 28/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html> |
| 3 | - **Tham gia Sự kiện 2 — AWS Cloud & AI Day Vietnam 2026 (Watch Party tại Văn phòng AWS TP.HCM):** <br>&emsp; + Theo dõi trực tiếp các phiên Keynote từ đầu cầu JW Marriott Hà Nội về cách hệ thống **Agentic AI** giúp doanh nghiệp hiện đại hóa và mở rộng quy mô <br>&emsp; + Nghe các chuyên đề kỹ thuật thuộc nhánh **"Builders x AI"** và giao lưu kết nối với cộng đồng kỹ sư đám mây tại TP.HCM | 29/09/2026 | 29/09/2026 | [Event 2](../../4-eventparticipated/4.2-event2/) |
| 4 | - **Học dịch vụ 2 — Amazon VPC (Ngày 2/2):** <br>&emsp; + Học cấu hình **Route Table** định tuyến gói tin <br>&emsp; + Phân biệt **Security Group** (*stateful*, lọc cổng ở cấp độ máy chủ như `:22`, `:8080`) với **Network ACL** (*stateless*, lọc ở cấp độ subnet) | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> |
| 5 | - **Học dịch vụ 3 — Amazon EC2 & Amazon EBS:** <br>&emsp; + Tìm hiểu *AMI (Amazon Linux 2023)*, các dòng máy *Instance Types (`t3.micro`, `t3.small`)*, ổ cứng khối **Amazon EBS**, vòng đời `Stop / Reboot / Terminate` và quản lý tiến trình bằng `systemd` <br>&emsp; + Thực hành tạo thử EC2 Linux lab, kiểm tra kết nối rồi **Terminate** sạch máy lab và ổ EBS cuối buổi | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html> <br> <https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html> |
| 6 | - **Ôn tập cuối tuần về Mạng & Máy chủ ảo:** <br>&emsp; + Hệ thống lại sơ đồ định tuyến VPC (Subnet, IGW, Route Table, Security Group) và vòng đời EC2/EBS <br>&emsp; + Thực hành phân biệt nhanh lỗi mạng (*Timeout*) với lỗi quyền (*AccessDenied*) | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> |
| 7 - CN | - **Nghỉ cuối tuần (Off):** Nghỉ ngơi cuối tuần trước khi sang nhóm dịch vụ Lưu trữ, AI Speech và Xác thực | 03/10/2026 | 04/10/2026 | - |

### Kết quả đạt được tuần 3:

* Nắm chắc kiến trúc mạng **Amazon VPC** (Subnet, IGW, Route Table, Security Group) và cách vận hành máy chủ **Amazon EC2 + EBS** kèm dọn sạch tài nguyên lab.
* Tích lũy thêm góc nhìn thực tiễn quý giá về xu hướng **Agentic AI ("Builders x AI")** tại *AWS Cloud & AI Day Vietnam 2026*.
