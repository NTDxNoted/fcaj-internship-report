---
title: "Blog 3"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
translationKey: "blog-3"
---

# AWS WELL-ARCHITECTED FRAMEWORK: NỀN TẢNG CHO MỘT HỆ THỐNG CLOUD CHUYÊN NGHIỆP

> **Ghi chú:** Đây là bài viết của thành viên trong nhóm (**Nguyễn Đình Đạt**), không phải bài do tôi trực tiếp đăng. Phần nội dung dưới đây là bản tóm tắt bằng lời của tôi dựa trên bài đăng gốc.

Bài viết giới thiệu **AWS Well-Architected Framework** như một bộ nguyên tắc thiết kế mà người làm cloud nên biết, dựa trên kinh nghiệm tổng hợp từ rất nhiều hệ thống thực tế. Tác giả nhấn mạnh rằng dựng một EC2 hay S3 bucket thì dễ, nhưng để hệ thống ổn định, an toàn và tối ưu chi phí thì cần cách nhìn có hệ thống.

**Các điểm chính cần biết:**

* Framework gồm **6 trụ cột**: *Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization* và *Sustainability*.
* Mỗi trụ cột kèm các việc làm thực tế, ví dụ dùng **Infrastructure as Code** và **CloudWatch** cho vận hành, **Least Privilege** với IAM và mã hóa dữ liệu cho bảo mật.
* Độ tin cậy dựa vào triển khai **nhiều Availability Zone**, **Auto Scaling** và kế hoạch **Backup/Restore**; hiệu năng và chi phí dựa vào chọn đúng tài nguyên, cache, **S3 Lifecycle Rules**, **Reserved Instances** hoặc **Savings Plans**.
* **Tính bền vững (Sustainability)** là trụ cột được bổ sung sau, hướng tới hệ thống hiệu quả hơn về tài nguyên và năng lượng.
* **Bài học chính:** Xem framework như một **checklist** để định kỳ đánh giá hệ thống, không phải bộ quy tắc bắt buộc phải áp dụng đủ ngay từ đầu.

Bài này hữu ích khi bạn cần một khung chung để rà soát kiến trúc trên AWS theo từng trụ cột.

### Hình ảnh bài đăng

{{< blog-image file="blog3-well-architected.png" alt="Ảnh chụp bài đăng Blog 3 về AWS Well-Architected Framework của Nguyễn Đình Đạt" caption="Hình 3.3.1. Bài đăng Blog 3 của thành viên nhóm Nguyễn Đình Đạt: AWS Well-Architected Framework." >}}

### Liên kết bài đăng

* **Nguyễn Đình Đạt | Facebook:** [Xem bài đăng gốc trên Facebook](https://www.facebook.com/groups/660548818043427/user/100084999555316?locale=vi_VN)

---

### Tóm tắt chi tiết (Guide)

#### Tóm tắt bài "AWS Well-Architected Framework: Nền tảng cho một hệ thống cloud chuyên nghiệp"

Phần này là bản tóm tắt bằng lời của tôi dựa trên bài đăng của **Nguyễn Đình Đạt**; nội dung gốc xem ở liên kết và ảnh chụp phía trên.

##### Bối cảnh

Tác giả mở đầu rằng với người mới, tạo một EC2 hay một S3 bucket để ứng dụng chạy được không quá khó. Khó hơn là xây hệ thống vận hành ổn định khi lượng truy cập tăng đột biến, an toàn trước rủi ro bảo mật và vẫn tối ưu chi phí. **AWS Well-Architected Framework** tổng hợp kinh nghiệm từ rất nhiều hệ thống thực tế thành **6 trụ cột thiết kế**.

##### Sáu trụ cột và việc làm thực tế

* **Operational Excellence (Vận hành hiệu quả):** Tự động hóa hạ tầng, quản lý thay đổi và cải thiện cách phản ứng khi có sự cố. *Thực tế:* dùng **Infrastructure as Code** thay vì cấu hình thủ công, kiểm soát và theo dõi mọi thay đổi, dùng **CloudWatch** để giám sát log, metric và cảnh báo sớm.
* **Security (Bảo mật):** Áp dụng bảo vệ nhiều lớp để giảm rủi ro. *Thực tế:* cấp quyền theo **Least Privilege** với IAM, mã hóa dữ liệu khi lưu trữ và khi truyền tải, dùng **GuardDuty** và **Security Hub** để giám sát mối đe dọa, hạn chế tối đa dùng Root Account.
* **Reliability (Độ tin cậy):** Hệ thống tốt phải có khả năng phục hồi khi sự cố xảy ra. *Thực tế:* triển khai trên **nhiều Availability Zone**, dùng **Auto Scaling** để tự mở rộng hoặc thu hẹp, xây dựng kế hoạch **Backup và Restore** tự động.
* **Performance Efficiency (Hiệu năng tối ưu):** Dùng đúng tài nguyên cho đúng nhu cầu để đạt hiệu suất cao và tránh lãng phí. *Thực tế:* chọn EC2 phù hợp workload, dùng cache như **ElastiCache** hoặc **CloudFront**, cân nhắc **Serverless** để giảm tải việc quản lý hạ tầng.
* **Cost Optimization (Tối ưu chi phí):** Không phải cắt giảm tài nguyên bằng mọi giá mà là dùng tài nguyên hiệu quả nhất. *Thực tế:* thường xuyên rà soát và loại bỏ tài nguyên không dùng, đặt **S3 Lifecycle Rules** để chuyển dữ liệu ít truy cập sang **Glacier**, tận dụng **Reserved Instances** hoặc **Savings Plans** cho hệ thống chạy ổn định lâu dài.
* **Sustainability (Tính bền vững):** Trụ cột bổ sung gần đây, hướng tới hệ thống hiệu quả và thân thiện hơn với môi trường. *Thực tế:* tối ưu mã nguồn để giảm tiêu thụ tài nguyên, loại bỏ dữ liệu và tài nguyên dư thừa, ưu tiên dòng chip hiện đại như **AWS Graviton**.

##### Bài học rút ra

Tác giả khuyên không xem framework là bộ quy tắc bắt buộc phải áp dụng đủ ngay từ đầu, mà là **checklist để định kỳ đánh giá hệ thống**: đâu là điểm mạnh, đâu là rủi ro còn tồn tại và đâu là hạng mục cần cải thiện. Xây dựng kiến trúc là quá trình liên tục, và mỗi lần rà soát theo framework giúp hiểu rõ hệ thống hơn và ra quyết định phù hợp hơn.
