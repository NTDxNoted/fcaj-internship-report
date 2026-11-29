---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Khởi động chặng **Triển khai Idea dự án End-to-End — Phần 1**: thiết kế chi tiết lược đồ cơ sở dữ liệu PostgreSQL (trên Supabase) và khởi tạo mã nguồn **Backend Spring Boot (Java 21)** cho dự án **Signly (Alphabet Universe)**.
* Phát triển và ghép nối các dịch vụ AWS đầu tiên vào Backend gồm **Amazon Cognito** (xác thực chữ ký JWT qua JWKS), **Amazon Polly** (tổng hợp giọng đọc tiếng Anh MP3) và **Amazon S3** (upload ảnh/audio & ký Presigned URL).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thiết kế và khởi tạo 13 bảng dữ liệu quan hệ trên **PostgreSQL (Supabase)** (`users, topics, vocabularies, user_vocabulary_progress, game_sessions, weekly_scores...`) <br> - Tạo **Amazon Cognito User Pool** và App Client `AlphabetUniverse` tại Region `us-east-1` | 26/10/2026 | 26/10/2026 | <https://www.postgresql.org/docs/current/ddl.html> <br> <https://docs.aws.amazon.com/cognito/latest/developerguide/getting-started-user-pools-application.html> |
| 3 | - Khởi tạo dự án **Backend Spring Boot**, kết nối PostgreSQL qua JDBC TLS (`:5432`) <br> - Xây dựng module `auth`, `security` và `user`: xác thực Bearer Token qua Cognito **JWKS**, viết API đăng ký, xác nhận OTP, đăng nhập và đồng bộ người học (`/api/v1/auth/sync`) | 27/10/2026 | 27/10/2026 | <https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html> |
| 4 | - *(Lên văn phòng AWS làm dự án)* Xây dựng module `topic` và `vocabulary`: viết CRUD quản lý chủ đề, từ vựng và tích hợp gọi HTTPS sang **Merriam-Webster Dictionary API** để tự động điền phiên âm quốc tế IPA | 28/10/2026 | 28/10/2026 | <https://dictionaryapi.com/> |
| 5 | - Xây dựng module `storage` tích hợp **AWS SDK for Java v2**: <br>&emsp; + Gọi **Amazon Polly** (`SynthesizeSpeech`) sinh file phát âm tiếng Anh định dạng MP3 <br>&emsp; + Đẩy ảnh chủ đề (`topic-images/*`) và MP3 (`vocabulary-audio/*`) lên **Amazon S3**, viết hàm sinh **Presigned GET URL** | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3.html> <br> <https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-polly.html> |
| 6 | - **Ngày review code & Check lỗi sớm tầng lõi Backend:** <br>&emsp; + Dùng Postman kiểm tra luồng Đăng ký -> OTP -> Tạo từ vựng -> Sinh MP3 Polly lên S3 -> Nghe thử qua Presigned URL <br>&emsp; + Chuẩn hóa bộ xử lý ngoại lệ chung (`common`) và kiểm tra phân quyền Role | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| 7 - CN | - **Nghỉ cuối tuần (Off):** Nghỉ ngơi cuối tuần sau tuần đầu hiện thực hóa dự án | 31/10/2026 | 01/11/2026 | - |

### Kết quả đạt được tuần 7:

* Xây dựng xong lược đồ PostgreSQL 13 bảng và phần lõi **Backend Spring Boot** kết nối trực tiếp với **Amazon Cognito**, **Amazon Polly**, **Amazon S3** và **Merriam-Webster API**.
* Tự động hóa hoàn toàn luồng tạo từ vựng tiếng Anh có sẵn phiên âm IPA và giọng đọc MP3 lưu trữ riêng tư trên S3.
