---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch Event 1: Xây dựng AI Chatbot hỗ trợ nội bộ & phân tích báo lỗi với Claude (26/09/2026)

### Mục Đích Của Sự Kiện

- Tìm hiểu bài toán thực tế khi triển khai **AI Chatbot nội bộ** giúp nhân viên các phòng ban giải quyết vướng mắc nhanh chóng trong công việc hằng ngày.
- Hiểu cách ứng dụng AI để tiếp nhận thông tin báo lỗi từ các phòng ban không chuyên kỹ thuật, tự động phân tích nguyên nhân sơ bộ và tổng hợp thành **case / ticket rõ ràng** chuyển giao cho đội ngũ Developer vá lỗi.
- Nắm bắt quy trình từng bước triển khai một Chatbot qua mô hình **Claude** cùng các thành phần kiến trúc quan trọng: *Context, Memory, Response Filtering (Guardrails)* và *Phân quyền (Authorization)*.

### Nội Dung Nổi Bật

#### 1. Bài toán tối ưu phối hợp giữa các phòng ban và đội ngũ Developer
- Trong vận hành thực tế, báo lỗi từ các phòng ban nghiệp vụ gửi sang đội kỹ thuật thường thiếu thông tin tái hiện lỗi hoặc mô tả rời rạc, gây mất nhiều thời gian trao đổi qua lại.
- AI Chatbot đóng vai trò cầu nối thông minh: đặt câu hỏi làm rõ triệu chứng với người báo lỗi, đối chiếu tài liệu/log hệ thống rồi chuẩn hóa thành bản mô tả kỹ thuật có cấu trúc để Developer xử lý nhanh hơn.

#### 2. Quy trình triển khai Chatbot với Claude & Thiết lập môi trường Context
- Cách khởi tạo kết nối tới mô hình **Claude** (thông qua API / Amazon Bedrock) và xây dựng *System Prompt* định hình vai trò chuyên biệt cho trợ lý nội bộ.
- **Thiết lập môi trường Context:** Cung cấp đúng và đủ tài liệu nội bộ, quy trình nghiệp vụ và dữ liệu liên quan để mô hình trả lời bám sát thực tế doanh nghiệp thay vì suy đoán lan man (*hallucination*).

#### 3. Quản lý Bộ nhớ hội thoại (Memory), Màng lọc phản hồi & Phân quyền
- **Memory (Bộ nhớ hội thoại):** Giữ mạch ngữ cảnh xuyên suốt nhiều lượt hỏi đáp để người dùng không phải lặp lại thông tin lỗi từ đầu, đồng thời tóm tắt lịch sử khi phiên trò chuyện dài.
- **Màng lọc phản hồi (Response Filtering / Guardrails):** Kiểm soát đầu vào và đầu ra của AI nhằm chặn thông tin nhạy cảm, ngôn từ không phù hợp hoặc việc tiết lộ chi tiết cấu hình mật ra ngoài phạm vi cho phép.
- **Phân quyền (Access Control):** Đảm bảo nhân viên thuộc phòng ban nào chỉ truy vấn được dữ liệu/tài liệu thuộc đúng quyền hạn của phòng ban đó — kết nối chặt với tư duy *Least Privilege* đang học trong tuần về AWS IAM.

### Những Gì Học Được & Ứng Dụng Thực Tế

- Hiểu rằng một hệ thống AI hữu ích trong doanh nghiệp không chỉ nằm ở việc gọi API sinh chữ mà nằm ở **thiết kế luồng ngữ cảnh (Context)**, **kiểm soát an toàn phản hồi** và **phân quyền dữ liệu chặt chẽ**.
- Gợi mở tư duy thiết kế phân tách rõ quyền hạn giữa người học (`LEARNER`) và quản trị viên (`ADMIN`) cũng như chuẩn hóa thông báo lỗi rõ ràng khi xây dựng dự án **Signly** của nhóm.

### Hình ảnh check-in tham gia sự kiện

{{< event-image file="event1-26092026.jpg" alt="Ảnh check-in tham gia Event 1 tại Văn phòng AWS TP.HCM ngày 26/09/2026" caption="Hình 4.1. Check-in tham gia buổi chia sẻ xây dựng AI Chatbot nội bộ với Claude tại Văn phòng AWS TP.HCM (26/09/2026)." >}}
