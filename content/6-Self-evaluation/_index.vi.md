---
title: "Tự đánh giá"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong suốt thời gian tham gia chương trình thực tập **First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Việt Nam** từ ngày **14/09/2026** đến ngày hoàn thành báo cáo **25/11/2026** (trước mốc kết thúc **30/11/2026**), tôi đã có cơ hội học hỏi bài bản kiến thức điện toán đám mây từ nền tảng tới triển khai thực tế, đồng thời rèn luyện kỹ năng làm việc trong một dự án sản phẩm hoàn chỉnh.

Trong dự án nhóm **Signly (Alphabet Universe)** — nền tảng học từ vựng tiếng Anh tương tác bằng cử chỉ tay và giọng đọc AI trên AWS — tôi trực tiếp tham gia phát triển giao diện Frontend (**React 19, TypeScript, MediaPipe Hands 60fps**), tích hợp xác thực **Amazon Cognito + Google OAuth2 PKCE**, xử lý phát âm **Amazon S3 / Polly**, kết nối API qua **Amazon CloudFront HTTPS Proxy** và đóng gói triển khai trên **AWS Amplify Hosting** cũng như **Amazon EC2**. Qua quá trình học chậm chắc từng dịch vụ, tham gia các buổi chia sẻ chuyên môn và tự tay xử lý các sự cố trên môi trường Production (*Mixed Content*, *SPA Rewrite*, *Cognito Sign-out URL*, sao lưu PostgreSQL), tôi cảm nhận rõ sự tiến bộ của bản thân về cả tư duy hệ thống lẫn tác phong kỹ sư.

Để nhìn nhận khách quan quá trình thực tập của mình, tôi xin tự đánh giá theo 12 tiêu chí dưới đây:

| STT | Tiêu chí | Mô tả & Nhận xét cụ thể | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm vững nhóm dịch vụ AWS cốt lõi (`IAM, VPC, EC2, S3, Polly, Cognito, CloudFront, Amplify, CloudWatch/SNS`), triển khai được Frontend React/MediaPipe và kết nối mượt với Spring Boot Backend. | ✅ | ☐ | ☐ |
| 2 | **Khả năng tự học & nghiên cứu** | Duy trì nhịp học đều đặn suốt 6 tuần đầu từ tài liệu chính thức AWS Docs & Pricing Calculator; biết tự tra cứu và đối chiếu kiến trúc khi chuyển sang làm sản phẩm. | ✅ | ☐ | ☐ |
| 3 | **Tính chủ động trong công việc** | Chủ động rà soát luồng nghiệp vụ học 5 từ, tự bổ sung các ràng buộc mở khóa chế độ chơi (`CHECKPOINT`/`REVIEW`), tự động làm mới S3 Presigned URL và viết Unit Test kiểm chứng. | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành các tính năng và bản báo cáo đúng tiến độ trước hạn `30/11/2026`, chú trọng kiểm tra chi phí và dọn dẹp tài nguyên lab để bảo toàn quỹ AWS Credits. | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật & tuân thủ quy định** | Tuân thủ đúng nội quy chương trình FCAJ, bảo mật khóa truy cập (không commit `.env` hay file credentials lên Git), hoàn thành tốt việc lên văn phòng và tham gia đủ 4 sự kiện. | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Luôn tiếp thu góp ý từ Mentor, Admin FCAJ và thành viên nhóm để tinh chỉnh lại UI/UX (thay `window.confirm` bằng Toast UX, sửa giao diện select, tối ưu luồng Logout). | ☐ | ✅ | ☐ |
| 7 | **Kỹ năng giao tiếp** | Biết cách tóm tắt lỗi kèm hình ảnh/log cụ thể (như hướng dẫn step-by-step chỉnh Allowed Sign-out URLs trên Cognito cho thành viên phụ trách Auth). | ☐ | ✅ | ☐ |
| 8 | **Làm việc nhóm (Teamwork)** | Phối hợp nhịp nhàng với các bạn phụ trách Backend, Database và Auth để "bắt tay 2 đầu" giữa Amplify Frontend, CloudFront API và Cognito Hosted UI. | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng Mentor, Admin và các thành viên trong nhóm; tích cực giao lưu học hỏi tại các buổi Event & Watch Party ở Văn phòng AWS. | ✅ | ☐ | ☐ |
| 10 | **Năng lực giải quyết vấn đề** | Phân tách được gốc rễ sự cố thực tế: xử lý *Mixed Content* bằng CloudFront Reverse Proxy, *404 SPA* bằng Amplify `200 Rewrite`, lỗi phát âm S3 và lỗi `400` khi Logout Cognito. | ✅ | ☐ | ☐ |
| 11 | **Đóng góp cho Workshop & Dự án** | Đóng góp trực tiếp vào mã nguồn Frontend/UX, kiểm thử Vitest, sao lưu schema PostgreSQL (`wordmotion_backup.sql`), tài liệu hóa kiến trúc 20 luồng và hoàn thiện báo cáo Hugo. | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Tự đánh giá hoàn thành tốt mục tiêu đề ra ban đầu cho kỳ thực tập First Cloud AI Journey. | ✅ | ☐ | ☐ |

### Điểm cần cải thiện trong thời gian tới

* **Tự động hóa hạ tầng bằng IaC (Infrastructure as Code):** Hiện tại phần lớn tài nguyên AWS của dự án được cấu hình thủ công trên Console và tài liệu hóa quy trình tái lập; sắp tới cần luyện tập thêm **AWS CDK** hoặc **Terraform** để dựng toàn bộ VPC, EC2, S3, CloudFront chỉ bằng mã lệnh.
* **Kỹ năng trình bày kỹ thuật & Tiếng Anh chuyên ngành:** Rèn luyện cách viết tài liệu kiến trúc súc tích hơn và tự tin thuyết trình mạch lạc trước hội đồng bằng cả Tiếng Việt lẫn Tiếng Anh.
* **Quản lý thời gian khi gỡ lỗi (*Time-boxing*):** Đặt giới hạn thời gian cụ thể cho từng giả thuyết khi điều tra lỗi tích hợp Cloud/OAuth để tránh sa đà quá sâu vào một điểm nhỏ trước khi trao đổi với đồng đội.
