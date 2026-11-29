---
title: "Event 4"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch Event 4: Đưa ứng dụng AI từ Prototype lên Production (14/11/2026)

### Mục Đích Của Sự Kiện

- Lắng nghe các anh/chị **Admin chương trình FCAJ** chia sẻ kiến thức thực tiễn về khoảng cách giữa một bản thử nghiệm chạy được trên máy cá nhân (*Prototype*) và một hệ thống vận hành thực tế phục vụ người dùng (*Production*).
- Phân tích có hệ thống 5 yếu tố quyết định khi đưa sản phẩm AI/Cloud lên Production: **Model, Security, Reliability, Scalability** và **Cost**.

### Nội Dung Nổi Bật

#### 1. Lựa chọn Mô hình (Model Selection)
- Không phải lúc nào mô hình lớn nhất, đắt nhất cũng là lựa chọn tối ưu cho Production; cần cân nhắc độ trễ phản hồi (*latency*), độ chính xác theo đúng tác vụ chuyên biệt và khả năng kết hợp xử lý ở phía biên/client khi phù hợp.

#### 2. Bảo mật (Security)
- Tuyệt đối không lưu cứng khóa bí mật trong mã nguồn; áp dụng **IAM Role**, kiểm soát xác thực người dùng chặt chẽ (như OAuth2/JWT), bọc mã hóa TLS/HTTPS đầu cuối và giới hạn quyền truy cập dữ liệu theo nguyên tắc tối thiểu.

#### 3. Độ tin cậy (Reliability) & Khả năng mở rộng (Scalability)
- Thiết kế ứng dụng có cơ chế tự phục hồi khi tiến trình gặp lỗi, tách biệt phần lưu trữ file tĩnh/media sang dịch vụ đối tượng như **Amazon S3 + CDN CloudFront** để giảm tải cho máy chủ Backend, đồng thời trang bị hệ thống theo dõi log và cảnh báo sớm (**CloudWatch + SNS**).

#### 4. Tối ưu chi phí (Cost Optimization)
- Hiểu rõ cách tính cước của từng thành phần trước khi triển khai thật: tận dụng bộ nhớ đệm/lưu trữ lại kết quả tổng hợp AI (ví dụ sinh file âm thanh 1 lần rồi lưu S3 thay vì gọi lại AI mỗi lần người dùng bấm nghe) và theo dõi sát ngân sách bằng **AWS Budgets / Pricing Calculator**.

### Những Gì Học Được & Ứng Dụng Thực Tế

- 5 tiêu chí từ buổi chia sẻ trở thành kim chỉ nam trực tiếp khi nhóm triển khai dự án **Signly** lên Production:
  - **Model & Cost:** Chạy nhận diện bàn tay trực tiếp trên trình duyệt qua Web Worker (**MediaPipe**) để độ trễ bằng 0 và không tốn phí GPU server; gọi **Amazon Polly** đúng 1 lần lưu MP3 vào **S3** để tiết kiệm chi phí.
  - **Security & Reliability:** Dùng **IAM Role** cho EC2, xác thực **Cognito PKCE**, bọc HTTPS qua **CloudFront + AWS Amplify**, chạy `systemd` tự khởi động lại và gắn cảnh báo **CloudWatch + SNS**.

### Hình ảnh check-in tham gia sự kiện

{{< event-image file="event4-14112026-checkin.jpg" alt="Ảnh check-in tham gia Event 4 tại Văn phòng AWS TP.HCM ngày 14/11/2026" caption="Hình 4.4. Check-in tham gia buổi chia sẻ đưa ứng dụng AI từ Prototype lên Production tại Tầng 26, Văn phòng AWS TP.HCM (14/11/2026)." >}}
