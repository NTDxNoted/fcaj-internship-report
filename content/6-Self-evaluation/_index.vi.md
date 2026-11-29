---
title: "Tự đánh giá"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
translationKey: "self-evaluation-6"
---

Trong thời gian tham gia chương trình thực tập **First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Việt Nam** từ ngày **14/09/2026** đến ngày hoàn thành báo cáo **29/11/2026** (trước mốc kết thúc **30/11/2026**), em có cơ hội tiếp cận kiến thức điện toán đám mây và đưa trực tiếp vào một sản phẩm thực tế của nhóm.

Trong dự án **Signly (Alphabet Universe)** — nền tảng học từ vựng tiếng Anh tương tác bằng cử chỉ tay và giọng đọc AI trên AWS — em phụ trách chính phần Frontend (**TypeScript và CSS**, nhận diện cử chỉ tay **MediaPipe Hands 60fps**), luồng xác thực **Amazon Cognito + Google OAuth2 PKCE**, phát âm **Amazon S3 / Polly**, kết nối API qua **Amazon CloudFront HTTPS Proxy** và triển khai trên **AWS Amplify Hosting**. Bản thân em không phải tuýp người thích học lý thuyết dàn trải mà thiên về suy luận nguyên nhân, thử đi thử lại nhiều phương án thực tế để tìm con đường gọn và tối ưu nhất. Quá trình tự xử lý các lỗi thật trên môi trường Production (*Mixed Content*, *SPA Rewrite*, *Cognito Sign-out URL*, độ trễ cử chỉ tay) giúp em thấy rõ điểm mạnh về gỡ lỗi cũng như những phần nền tảng cần tiếp tục rèn thêm.

### Bảng tự đánh giá

Để nhìn nhận khách quan và khiêm tốn quá trình thực tập của mình, em tự đánh giá theo 12 tiêu chí dưới đây:

| STT | Tiêu chí | Mô tả & Nhận xét cụ thể | Tốt | Khá | Trung bình |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Áp dụng được nhóm dịch vụ AWS cốt lõi (`IAM, VPC, EC2, S3, Polly, Cognito, CloudFront, Amplify, CloudWatch/SNS`) và Frontend TypeScript/CSS vào dự án; kiến thức lý thuyết AWS vẫn ở mức nền tảng, cần đào sâu thêm. | ☐ | ✅ | ☐ |
| 2 | **Khả năng tự học & nghiên cứu** | Dù không phải người thích học lý thuyết suông nhưng tiếp thu khá nhanh và nắm ý chính tốt khi áp dụng vào bài toán thật; tuy nhiên đôi lúc lướt nhanh, chưa đọc thật kỹ các chi tiết nhỏ. | ☐ | ✅ | ☐ |
| 3 | **Tính chủ động trong công việc** | Chủ động tìm hướng làm gọn và tối ưu chi phí/trải nghiệm (dùng CloudFront Reverse Proxy thay ALB, tự làm mới S3 Presigned URL, thêm ràng buộc học-chơi và viết Unit Test Vitest). | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Theo sát đầu việc đã nhận, kiểm tra sản phẩm chạy ổn định trên môi trường thật, chú ý tiết kiệm AWS Credits và hoàn thiện báo cáo trước hạn `30/11/2026`. | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật & tuân thủ quy định** | Giữ kỷ luật theo hướng rõ ràng, thực tế chứ không quá khắt khe hay máy móc — bảo mật tuyệt đối credentials/key không đẩy lên Git, bám mốc tiến độ và tham gia đủ 4 sự kiện. | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng tiếp nhận góp ý rõ ràng từ Mentor, Admin và đồng đội; chịu khó thử lại nhiều phương án khác nhau để cải thiện UX và độ mượt của sản phẩm. | ☐ | ✅ | ☐ |
| 7 | **Kỹ năng giao tiếp** | Trao đổi thẳng thắn, rõ ràng; thường đính kèm ảnh chụp, log mạng và các bước tái hiện cụ thể để đồng đội nắm nhanh vấn đề (ví dụ đồng bộ Allowed Sign-out URLs trên Cognito). | ✅ | ☐ | ☐ |
| 8 | **Làm việc nhóm (Teamwork)** | Phối hợp ổn định, phân định rõ đầu việc với các bạn phụ trách Backend, Database và Auth khi ghép nối hai đầu giữa Amplify, CloudFront, EC2 và Cognito. | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Giữ thái độ tôn trọng, cởi mở và minh bạch khi trao đổi với anh/chị Mentor, Admin FCAJ và các thành viên trong nhóm. | ✅ | ☐ | ☐ |
| 10 | **Năng lực giải quyết vấn đề** | Điểm mạnh nổi bật nhất: thích suy luận logic để tìm gốc rễ sự cố và kiên trì thử nghiệm lại nhiều hướng (*Mixed Content* qua CloudFront, *SPA 404* bằng Amplify `200 Rewrite`, lỗi phát âm S3, lỗi `400` Logout Cognito). | ✅ | ☐ | ☐ |
| 11 | **Đóng góp cho Workshop & Dự án** | Đóng góp trực tiếp vào mã nguồn Frontend/UX, kiểm thử Vitest, sao lưu PostgreSQL (`wordmotion_backup.sql`) và hoàn thiện báo cáo Hugo song ngữ; có thể mở rộng thêm đóng góp trực tiếp ở phần hạ tầng Backend/IaC. | ☐ | ✅ | ☐ |
| 12 | **Tổng thể** | Hoàn thành mục tiêu kỳ thực tập với điểm mạnh về suy luận, gỡ lỗi thực tế và làm việc nhóm rõ ràng; vẫn còn nhiều dư địa để củng cố chiều sâu kiến thức AWS. | ☐ | ✅ | ☐ |

### Điểm cần cải thiện trong thời gian tới

* **Củng cố nền tảng lý thuyết AWS có hệ thống hơn:** Vì quen học theo lối thực chiến và tối ưu trực tiếp theo bài toán, em cần dành thêm thời gian đọc kỹ nguyên lý cốt lõi của các dịch vụ AWS để không chỉ làm cho chạy được mà còn lý giải chặt chẽ các đánh đổi kiến trúc.
* **Nâng cao khả năng tự triển khai độc lập & IaC:** Luyện tập tự dựng các dịch vụ AWS cơ bản cả thủ công lẫn bằng **AWS CDK / Terraform**, giảm phụ thuộc vào công cụ hỗ trợ để đảm bảo hạ tầng rõ ràng, nhất quán và dễ tái lập.
* **Quản lý thời gian khi thử nghiệm (*Time-boxing*):** Khi gỡ lỗi hoặc tối ưu thường dễ mải mê thử nhiều hướng liên tiếp; em cần đặt mốc thời gian cụ thể hơn để cân bằng giữa việc thử nghiệm sâu và tiến độ chung của nhóm.
