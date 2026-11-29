---
title: "Nhật ký công việc"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Trong suốt 11 tuần tham gia chương trình **First Cloud AI Journey (FCAJ)** (từ ngày **14/09/2026** đến ngày hoàn thành báo cáo **25/11/2026**, tiếp nối thông báo định hướng ngày **11/09/2026** trước mốc kết thúc **30/11/2026**), nhật ký công việc (Daily Worklog) của tôi được phân bổ thành 3 chặng rõ ràng, ưu tiên dành thời gian đầu học nền tảng thật kỹ với nhịp độ vừa sức, có ngày ôn tập củng cố và nghỉ cuối tuần:

1. **Chặng 1 — Học tập nền tảng AWS & DevOps (Tuần 1 – Tuần 6):** Tạo tài khoản AWS Free Plan, làm 5 nhiệm vụ nhận thêm \$100 Credit; học chậm chắc các dịch vụ cốt lõi sẽ dùng trong dự án (*IAM, VPC, EC2, EBS, S3, Polly, Cognito, CloudFront, Amplify*) đồng thời tìm hiểu mở rộng các dịch vụ Hạ tầng & DevOps quan trọng khác (*ALB & Auto Scaling, Docker & Amazon ECR/ECS, CodePipeline/CodeBuild, Systems Manager, CloudTrail, CloudWatch & SNS, AWS Pricing Calculator*) để hiểu bức tranh tổng thể và biết đánh đổi kiến trúc tối ưu chi phí theo **AWS Well-Architected Framework**.
2. **Chặng 2 — Triển khai Idea dự án End-to-End & Kiểm thử sửa lỗi (Tuần 7 – Tuần 10):** Xây dựng trọn vẹn từ thiết kế CSDL, phát triển **Backend Spring Boot**, phát triển **Frontend React + MediaPipe** nhận diện cử chỉ tay 60fps, ghép nối các dịch vụ AWS cho đến kiểm thử tích hợp toàn luồng (*End-to-End*), sao lưu dữ liệu và rà soát/khắc phục các lỗi thực tế.
3. **Chặng 3 — Deploy Production, Giám sát & Báo cáo dự án (Tuần 11):** Hoàn tất triển khai chính thức hệ thống **Signly (Alphabet Universe)** lên AWS Production, kích hoạt cảnh báo vận hành **CloudWatch + SNS**, lập dự toán/tối ưu chi phí kèm hướng dẫn *Clean-up* và đóng gói website báo cáo nộp trước hạn `30/11/2026`.

![Sơ đồ kiến trúc hệ thống Signly trên AWS](/images/signly-aws-architecture.jpg)

### Tổng quan lộ trình 11 tuần

**Tuần 1 (14/09/2026 – 20/09/2026):** [Khởi động FCAJ, tạo tài khoản AWS Free Plan và hoàn thành 5 nhiệm vụ nhận thêm $100 Credit](1.1-week1/)

**Tuần 2 (21/09/2026 – 27/09/2026):** [Tìm hiểu Hạ tầng toàn cầu AWS, Well-Architected Framework và học chuyên sâu AWS IAM](1.2-week2/)

**Tuần 3 (28/09/2026 – 04/10/2026):** [Học kiến trúc mạng đám mây Amazon VPC và máy chủ ảo Amazon EC2 & Amazon EBS](1.3-week3/)

**Tuần 4 (05/10/2026 – 11/10/2026):** [Học nhóm dịch vụ Lưu trữ, Giọng đọc AI & Xác thực: Amazon S3, Amazon Polly và Amazon Cognito](1.4-week4/)

**Tuần 5 (12/10/2026 – 18/10/2026):** [Tìm hiểu mở rộng Hạ tầng & CI/CD DevOps: ALB/Auto Scaling, ECR/ECS, CodePipeline và AWS Amplify](1.5-week5/)

**Tuần 6 (19/10/2026 – 25/10/2026):** [Học phân phối CDN & Giám sát vận hành DevOps: CloudFront, SSM, CloudTrail, CloudWatch/SNS & Dự toán chi phí](1.6-week6/)

**Tuần 7 (26/10/2026 – 01/11/2026):** [Triển khai Idea dự án (Phần 1): Thiết kế CSDL & Xây dựng lõi Backend Spring Boot nối Cognito, S3, Polly](1.7-week7/)

**Tuần 8 (02/11/2026 – 08/11/2026):** [Triển khai Idea dự án (Phần 2): Hoàn thiện nghiệp vụ Backend & Xây dựng Frontend Signly nối Cognito PKCE](1.8-week8/)

**Tuần 9 (09/11/2026 – 15/11/2026):** [Triển khai Idea dự án (Phần 3): Phát triển Game cử chỉ tay MediaPipe 60fps & Ràng buộc nghiệp vụ học-chơi](1.9-week9/)

**Tuần 10 (16/11/2026 – 22/11/2026):** [Kiểm thử End-to-End, Check/Sửa lỗi tích hợp (Audio, Toast UX, Mixed Content, Cognito) & Sao lưu DB](1.10-week10/)

**Tuần 11 (23/11/2026 – 25/11/2026):** [Deploy chính thức bản Production trên AWS, bật giám sát CloudWatch/SNS & Hoàn thiện Báo cáo dự án](1.11-week11/)
