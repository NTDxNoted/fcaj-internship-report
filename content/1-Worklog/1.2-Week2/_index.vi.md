---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Nắm vững hạ tầng toàn cầu của AWS (*Region, Availability Zone, Edge Location*), mô hình Chia sẻ trách nhiệm và 6 trụ cột của **AWS Well-Architected Framework**.
* Dành 3 ngày học thật kỹ dịch vụ cốt lõi đầu tiên là **AWS IAM**, chừa ngày Thứ 6 để ôn tập củng cố và nghỉ trọn cuối tuần.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Bài học nền tảng Cloud:** Học mở đầu khóa *AWS Cloud Practitioner Essentials* <br>&emsp; + Phân biệt **Region**, **Availability Zone (AZ)** và **Edge Location** <br>&emsp; + Đọc hiểu **Shared Responsibility Model** và 6 trụ cột thiết kế của **AWS Well-Architected Framework** (Security, Cost Optimization, Reliability...) | 21/09/2026 | 21/09/2026 | <https://explore.skillbuilder.aws/learn/courses/134/aws-cloud-practitioner-essentials> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| 3 | - **Học dịch vụ 1 — AWS IAM (Ngày 1/3) *(Lên văn phòng AWS học tập)*:** <br>&emsp; + Tìm hiểu *Principal, IAM User, User Group*, thiết lập Password Policy và nguyên tắc đặc quyền tối thiểu (*Least Privilege*) <br>&emsp; + Thực hành tạo IAM User riêng thay cho tài khoản Root trong thao tác hằng ngày | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 4 | - **Học dịch vụ 1 — AWS IAM (Ngày 2/3):** <br>&emsp; + Đọc cấu trúc JSON của **IAM Policy** (`Version, Statement, Effect, Action, Resource, Condition`) <br>&emsp; + Phân biệt *AWS Managed Policy*, *Customer Managed Policy* và *Inline Policy*; hiểu quy tắc ưu tiên cao nhất của `Explicit Deny` | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html> |
| 5 | - **Học dịch vụ 1 — AWS IAM (Ngày 3/3):** <br>&emsp; + Học chuyên sâu về **IAM Role** và **Instance Profile** <br>&emsp; + Phân biệt **Trust Policy** (*ai được nhận role*) và **Permission Policy** (*role được thao tác tài nguyên nào*) để máy chủ ứng dụng nhận credential tạm thời mà không lưu cứng Access Key | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html> |
| 6 | - **Ngày ôn tập củng cố cuối tuần:** <br>&emsp; + Tóm tắt lại 5 ý chính của IAM và tự trả lời câu hỏi phân biệt Authentication vs Authorization trên AWS <br>&emsp; + Xóa sạch các policy nháp đã tạo trong lúc thực hành | 25/09/2026 | 25/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 7 | - **Tham gia Sự kiện 1:** Tìm hiểu quy trình xây dựng **AI Chatbot nội bộ với Claude** hỗ trợ nhân viên phân tích báo lỗi và tạo ticket cho Developer; nắm các bước thiết lập *Context, Memory, Guardrails (màng lọc phản hồi)* và phân quyền truy cập | 26/09/2026 | 26/09/2026 | [Event 1](../../4-eventparticipated/4.1-event1/) |
| CN | - **Nghỉ cuối tuần (Off):** Nghỉ Chủ nhật để kiến thức nền tảng lắng đọng | 27/09/2026 | 27/09/2026 | - |

### Kết quả đạt được tuần 2:

* Nắm được tư duy thiết kế hệ thống chuẩn mực dựa trên **AWS Well-Architected Framework** (đặc biệt là hai trụ cột Bảo mật và Tối ưu chi phí).
* Hiểu sâu cơ chế phân quyền của **AWS IAM**, biết dùng IAM Role thay thế cho khóa truy cập tĩnh và biết cách tra cứu nguyên nhân lỗi `AccessDenied`.
