---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Học mở rộng các dịch vụ Hạ tầng chịu tải, Container và CI/CD liên quan đến **DevOps trên AWS** (*ALB & Auto Scaling, Amazon ECR/ECS, AWS CodePipeline/CodeBuild* và **AWS Amplify Hosting**) để nắm bức tranh triển khai thực tế của doanh nghiệp.
* Phân tích ưu/nhược điểm và chi phí của từng phương án DevOps nhằm chọn ra kiến trúc phù hợp nhất với quy mô dự án nhóm trong hạn mức \$200 AWS Credits.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tìm hiểu Cân bằng tải & Co giãn tự động — ALB & Auto Scaling (1 ngày):** <br>&emsp; + Học nguyên lý hoạt động của **Application Load Balancer** (Listener `:443`, Target Group, Health Check) và **EC2 Auto Scaling Group** <br>&emsp; + Ghi chú bài học chi phí: ALB tính phí duy trì theo giờ liên tục, cần cân nhắc kỹ với môi trường demo sinh viên ít máy chủ | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html> <br> <https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html> |
| 3 | - **Tìm hiểu Container DevOps — Docker, Amazon ECR & Amazon ECS (1 ngày):** <br>&emsp; + Học quy trình đóng gói ứng dụng thành Docker Image, lưu trữ trên **Amazon ECR** và điều phối bằng **Amazon ECS / AWS Fargate** <br>&emsp; + So sánh độ phức tạp vận hành và chi phí giữa chạy Container ECS với chạy trực tiếp JAR bằng `systemd` trên 1 máy chủ EC2 | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html> <br> <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html> |
| 4 | - **Tìm hiểu Infrastructure as Code & Tách biệt môi trường (1 ngày):** <br>&emsp; + Tìm hiểu khái niệm cơ bản về **AWS CloudFormation** và cách quản lý tham số tách biệt môi trường dev/prod <br>&emsp; + So sánh cách triển khai qua Console kèm tài liệu chuẩn hóa với việc tự động hóa hạ tầng cho bàn giao nhóm | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html> |
| 5 | - **Tìm hiểu CI/CD Pipeline — AWS CodeBuild, CodePipeline & AWS Amplify (Ngày 1/2):** <br>&emsp; + Tìm hiểu luồng tự động hóa build/test/deploy truyền thống bằng **AWS CodeBuild** và **AWS CodePipeline** <br>&emsp; + Bắt đầu tìm hiểu **AWS Amplify Hosting** cho ứng dụng Frontend hiện đại kết nối trực tiếp GitHub | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html> <br> <https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html> |
| 6 | - **Học AWS Amplify Hosting (Ngày 2/2) & Ôn tập so sánh kiến trúc DevOps:** <br>&emsp; + Học cách viết file cấu hình build `amplify.yml` và quy tắc **SPA Rewrite (`200 Rewrite`)** về `/index.html` <br>&emsp; + Ôn tập và rút ra quyết định thiết kế: chọn **AWS Amplify Hosting** cho Frontend CI/CD và **EC2 `systemd`** cho Backend (tạm chưa dùng ALB/ECS ở giai đoạn MVP để tiết kiệm tối đa AWS Credits mà vẫn dễ mở rộng về sau) | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/amplify/latest/userguide/build-settings.html> <br> <https://docs.aws.amazon.com/amplify/latest/userguide/redirects.html> |
| 7 - CN | - **Nghỉ cuối tuần (Off):** Nghỉ ngơi cuối tuần trước tuần cuối của chặng học lý thuyết AWS | 17/10/2026 | 18/10/2026 | - |

### Kết quả đạt được tuần 5:

* Mở rộng kiến thức sang nhóm dịch vụ **DevOps & Container trên AWS** (*ALB, Auto Scaling, ECR, ECS, CodeBuild, CodePipeline*), hiểu rõ khi nào cần kiến trúc Microservices/Container và khi nào nên giữ kiến trúc tinh gọn.
* Nắm chắc cơ chế CI/CD tự động của **AWS Amplify Hosting** và nêu được lý do thuyết phục khi lựa chọn dịch vụ cho dự án theo đúng trụ cột *Cost Optimization* của AWS Well-Architected.
