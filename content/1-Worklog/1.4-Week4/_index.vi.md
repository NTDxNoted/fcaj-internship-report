---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Học nhóm dịch vụ Lưu trữ đối tượng, Tổng hợp giọng nói AI và Quản lý danh tính gồm **Amazon S3** (2 ngày), **Amazon Polly** (1 ngày) và **Amazon Cognito** (2 ngày — kết hợp ôn tập vào chiều Thứ 6).
* Hiểu rõ cách kết hợp các dịch vụ Managed của AWS để xây dựng tính năng xác thực và phát âm thanh an toàn, tiết kiệm chi phí.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Học dịch vụ 4 — Amazon S3 (Ngày 1/2):** <br>&emsp; + Tìm hiểu mô hình Object Storage (*Bucket, Object Key, Prefix, Metadata `Content-Type`*), Versioning và cơ chế bảo vệ mặc định **Block Public Access** | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html> |
| 3 | - **Học dịch vụ 4 — Amazon S3 (Ngày 2/2) *(Lên văn phòng AWS học tập)*:** <br>&emsp; + Học chuyên sâu cơ chế **S3 Presigned URL**: cấp quyền đọc tạm thời cho ảnh và file âm thanh trong bucket riêng tư <br>&emsp; + Hiểu nguyên tắc lưu `object key` lâu dài trong CSDL thay vì lưu cứng URL có thời hạn | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| 4 | - **Học dịch vụ 5 — Amazon Polly (1 ngày):** <br>&emsp; + Tìm hiểu dịch vụ Text-to-Speech **Amazon Polly** (`SynthesizeSpeech`): chọn ngôn ngữ (`en-US`), giọng đọc (`Joanna`), *Standard / Neural Engine* và xuất file `MP3` <br>&emsp; + Học mô hình tối ưu chi phí: tổng hợp MP3 1 lần lưu vào S3, người dùng nghe lại qua Presigned URL mà không phải gọi lại Polly | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/polly/latest/dg/what-is.html> <br> <https://docs.aws.amazon.com/polly/latest/dg/getting-started.html> |
| 5 | - **Học dịch vụ 6 — Amazon Cognito (Ngày 1/2):** <br>&emsp; + Tìm hiểu **Cognito User Pool**, đăng ký xác thực OTP email, *App Client*, *Hosted UI* và liên kết đăng nhập **Google OAuth 2.0** | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html> <br> <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html> |
| 6 | - **Học dịch vụ 6 — Amazon Cognito (Ngày 2/2) & Ôn tập cuối tuần:** <br>&emsp; + Tìm hiểu luồng **Authorization Code + PKCE (`S256`)**, cấu trúc `ID / Access / Refresh Token` và xác minh chữ ký JWT bằng **JWKS** <br>&emsp; + Ôn tập kết hợp chuỗi dịch vụ `Cognito + Polly + S3` | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html> |
| 7 - CN | - **Nghỉ cuối tuần (Off):** Nghỉ cuối tuần trước khi tìm hiểu mở rộng nhóm dịch vụ DevOps & Hạ tầng ở Tuần 5 | 10/10/2026 | 11/10/2026 | - |

### Kết quả đạt được tuần 4:

* Nắm chắc cơ chế lưu trữ riêng tư của **Amazon S3** kết hợp **Presigned URL** và bài toán sinh giọng đọc tiếng Anh tiết kiệm chi phí bằng **Amazon Polly**.
* Nắm vững cơ chế xác thực hiện đại không dùng Client Secret trên trình duyệt nhờ **Amazon Cognito OAuth2 PKCE** và kiểm chứng chữ ký JWT qua **JWKS**.
