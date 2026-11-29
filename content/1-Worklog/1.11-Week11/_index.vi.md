---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Chốt **Deploy chính thức bản Production** của dự án **Signly (Alphabet Universe)** lên hạ tầng AWS (**AWS Amplify Hosting, Amazon CloudFront, Amazon EC2 + EBS + IAM Role, Amazon Cognito, Amazon S3, Amazon Polly**), kích hoạt giám sát vận hành **CloudWatch + SNS** và kiểm tra quản trị **SSM**.
* Biên soạn bộ tài liệu hướng dẫn triển khai tái lập (*Reproducible Guide*), bảng dự toán/tối ưu chi phí & quy trình *Clean-up*, đồng thời hoàn thiện trang web **Báo cáo thực tập & dự án** vào ngày **25/11/2026** để nộp trước hạn `30/11/2026`.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Hoàn tất Deploy Production & Bật giám sát trên AWS:** <br>&emsp; + Vận hành ổn định bản Production: Frontend trên **AWS Amplify** (`https://main.d3ffvw6ykpsyix.amplifyapp.com`), API HTTPS qua **CloudFront** (`https://dbnmkfeh4hw8u.cloudfront.net`) trỏ về **EC2 `t3.small`** chạy `systemd` <br>&emsp; + Kiểm tra theo dõi Log/Metric qua **Amazon CloudWatch**, cảnh báo email **Amazon SNS**, nhật ký **CloudTrail** và truy cập qua **SSM Session Manager** <br>&emsp; + Test nghiệm thu trọn vòng Live Demo từ Login -> Học từ -> Nghe audio S3/Polly -> Chơi game cử chỉ tay -> Logout | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 3 | - **Tài liệu hóa dự án, Dự toán chi phí & Khởi tạo Web Báo cáo:** <br>&emsp; + Biên soạn tài liệu kiến trúc và hướng dẫn triển khai tái lập từng bước (`AWS_ARCHITECTURE_AND_DEPLOYMENT_DESIGN.md` & `HUONG_DAN_DEPLOY_BE_EC2_KET_NOI_FE.md`) <br>&emsp; + Đối chiếu bảng dự toán **AWS Pricing Calculator**, kiểm tra hạn mức AWS Credits còn lại và viết hướng dẫn dọn dẹp tài nguyên (*Clean-up*) sau kỳ đánh giá <br>&emsp; + Dựng website báo cáo từ bộ `fcj-workshop-template` (Hugo) kèm cấu hình CI/CD (`hugo.yml` & `amplify.yml`) | 24/11/2026 | 24/11/2026 | <https://calculator.aws/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 4 | - **Hoàn thiện Báo cáo Dự án & Xuất bản Website nộp bài:** <br>&emsp; + Hoàn chỉnh toàn bộ **Daily Worklog 11 tuần** song ngữ (Tiếng Việt & Tiếng Anh) cùng hệ thống tài liệu tham khảo chính thức của AWS <br>&emsp; + Kiểm tra kỹ các minh chứng nộp bài (**Production Link**, **Source Code Links**, **Workshop/Report Link**, sơ đồ Architecture) và hoàn tất hồ sơ báo cáo đúng ngày 25/11/2026 trước hạn kết thúc 30/11/2026 | 25/11/2026 | 25/11/2026 | <https://gohugo.io/hosting-and-deployment/hosting-on-github/> <br> <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 11:

* Triển khai thành công và vận hành mượt mà hệ thống **Signly (Alphabet Universe)** trên môi trường Production của AWS kèm giám sát **CloudWatch + SNS** trong phạm vi ngân sách AWS Credits.
* Hoàn thiện đầy đủ bộ tài liệu triển khai End-to-End có thể tái lập, dự toán chi phí, hướng dẫn Clean-up và đóng gói chỉnh chu website **Báo cáo thực tập First Cloud AI Journey** sẵn sàng nộp bài trước hạn `30/11/2026`.
