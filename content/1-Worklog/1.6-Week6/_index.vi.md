---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Khép lại chặng 6 tuần học tập bằng nhóm dịch vụ Phân phối biên CDN và Giám sát vận hành DevOps gồm **Amazon CloudFront** (2 ngày), **AWS Systems Manager (SSM)**, **AWS CloudTrail** và **Amazon CloudWatch + Amazon SNS** (2 ngày).
* Chốt bản vẽ sơ đồ kiến trúc chuẩn AWS và lập bảng dự toán chi phí bằng **AWS Pricing Calculator** trước khi bắt tay triển khai dự án End-to-End từ Tuần 7.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Học Amazon CloudFront (Ngày 1/2):** <br>&emsp; + Tìm hiểu mạng phân phối nội dung **CDN** (*Distribution, Edge Location, Origin, Cache Behavior, TTL*), cơ chế **OAC** bảo vệ S3 và chính sách `Redirect HTTP to HTTPS` | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| 3 | - **Học Amazon CloudFront (Ngày 2/2):** <br>&emsp; + Học giải pháp dùng CloudFront làm **HTTPS Reverse Proxy** đứng trước EC2 `:8080` (`CachingDisabled`, `AllViewerExceptHostHeader`) <br>&emsp; + Hiểu cách CloudFront giải quyết gọn bài toán trình duyệt chặn *Mixed Content* (cấp HTTPS miễn phí không cần thuê ALB/Domain riêng) | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-viewers-to-cloudfront.html> |
| 4 | - **Học Quản trị & Kiểm toán DevOps — AWS Systems Manager & AWS CloudTrail *(Lên văn phòng AWS học tập)*:** <br>&emsp; + Tìm hiểu **SSM Session Manager** để DevOps truy cập quản trị EC2 an toàn trên trình duyệt/CLI mà không cần mở toang cổng SSH <br>&emsp; + Tìm hiểu **AWS CloudTrail** ghi vết kiểm toán mọi lệnh gọi API trên tài khoản AWS | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> <br> <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| 5 | - **Học Giám sát & Cảnh báo — Amazon CloudWatch & Amazon SNS (1 ngày):** <br>&emsp; + Phân biệt *Metrics, Logs, Alarms*, vai trò của **CloudWatch Agent** và cách đặt Retention cho Log Group <br>&emsp; + Học cách kết nối **CloudWatch Alarm** với **Amazon SNS** để tự động gửi email cảnh báo ngay khi CPU/hệ thống vượt ngưỡng | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 6 | - **Ngày ôn tập tổng kết 6 tuần học & Dự toán chi phí dự án:** <br>&emsp; + Cùng nhóm hoàn thiện sơ đồ kiến trúc 20 luồng của dự án **Signly (Alphabet Universe)** trên `draw.io` <br>&emsp; + Thực hành lập bảng ước tính chi phí hằng tháng bằng **AWS Pricing Calculator** (EC2 `t3.small`, EBS, S3, Polly, CloudFront, Amplify, Cognito, CloudWatch) | 23/10/2026 | 23/10/2026 | <https://calculator.aws/> <br> <https://aws.amazon.com/architecture/icons/> |
| 7 - CN | - **Nghỉ cuối tuần (Off):** Nghỉ ngơi nạp năng lượng trước khi bước vào 4 tuần triển khai Idea dự án End-to-End | 24/10/2026 | 25/10/2026 | - |

![Sơ đồ kiến trúc 20 luồng đã chốt sau 6 tuần học tập](/images/signly-aws-architecture.jpg)

### Kết quả đạt được tuần 6:

* Hoàn thành trọn vẹn chặng **6 tuần học nền tảng AWS & DevOps**: nắm chắc cả nhóm dịch vụ ứng dụng lẫn cụm vận hành/giám sát (**CloudFront, SSM, CloudTrail, CloudWatch + SNS**).
* Chốt xong sơ đồ kiến trúc chuẩn AWS và bảng dự toán chi phí trên **AWS Pricing Calculator**, sẵn sàng bước sang Tuần 7 hiện thực hóa ý tưởng dự án **Signly** từ đầu đến cuối.
