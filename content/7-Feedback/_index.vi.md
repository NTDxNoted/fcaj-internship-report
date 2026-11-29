---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 7. </b> "
translationKey: "feedback-7"
---

Qua quá trình tham gia chương trình **Workforce Bootcamp - First Cloud AI Journey (FCAJ)**, em có cơ hội học tập tại văn phòng AWS Việt Nam, trao đổi trực tiếp với các anh/chị Admin, Mentor và cùng nhóm triển khai dự án **Alphabet Universe (Signly)**. Dưới đây là những cảm nhận và góp ý thực tế của em sau kỳ thực tập.

### Đánh giá chung

#### 1. Môi trường học tập và làm việc
Không gian tại **Văn phòng AWS Việt Nam (Tầng 26, Tòa nhà Bitexco)** cởi mở, rõ ràng và giúp tập trung rất tốt. Dù là những buổi tự học cùng nhóm tại văn phòng hay tham gia các buổi Watch Party (*AWS Cloud & AI Day Vietnam 2026*), không khí đều khuyến khích trao đổi kỹ thuật thẳng thắn và thoải mái.

#### 2. Sự hỗ trợ của Mentor & đội ngũ Admin FCAJ
Các anh/chị Admin và Mentor rất gần gũi, thẳng thắn và thực tế — từ lúc góp ý tính khả thi của ý tưởng cho đến các buổi chia sẻ sát thực tiễn như **đưa ứng dụng AI từ Prototype lên Production** hay **buổi trò chuyện cùng CTO**. Thay vì đưa sẵn đáp án, các anh/chị gợi mở cách suy luận về bảo mật, tối ưu chi phí và dọn dẹp tài nguyên để sinh viên tự làm chủ hệ thống.

#### 3. Sự phù hợp với chuyên ngành Công nghệ thông tin
Chương trình kết nối trực tiếp kiến thức lập trình Web, Backend API và cơ sở dữ liệu đã học ở trường với quy trình triển khai, vận hành thực tế trên AWS, giúp việc học trở nên rõ ràng và có mục đích hơn nhiều.

#### 4. Cơ hội học hỏi và phát triển kỹ năng
Qua 11 tuần thực tập, giá trị lớn nhất em nhận được không chỉ là dùng các dịch vụ *EC2, S3, Polly, Cognito, CloudFront, Amplify, CloudWatch* mà còn là rèn kỹ năng suy luận gỡ lỗi — biết đọc log, kiểm tra Network DevTools, cân nhắc đánh đổi theo *AWS Well-Architected* và thử nghiệm phương án tối ưu chi phí.

#### 5. Văn hóa và tinh thần đồng đội
Nhóm em làm việc rõ đầu việc và trao đổi thẳng thắn. Mỗi khi phát sinh lỗi ghép nối (*CORS*, *Redirect URI*, *S3 Presigned URL*), cả nhóm giữ bình tĩnh, khoanh vùng nguyên nhân từng bước và kiểm chứng lại cùng nhau cho tới khi hệ thống chạy ổn định qua HTTPS.

#### 6. Điều kiện hỗ trợ & các buổi đào tạo chuyên đề
Việc có khung tiêu chuẩn Workshop rõ ràng, lịch học linh hoạt cùng chuỗi sự kiện chất lượng (*Chatbot AI với Claude, AWS Cloud & AI Day, CTO Talk, AI Prototype to Production*) giúp sinh viên dễ sắp xếp tiến độ và có động lực đi trọn vẹn đến cuối kỳ.

---

### Một số câu hỏi tổng kết

* **Điều bạn hài lòng nhất trong thời gian thực tập là gì?**  
  Khoảnh khắc hệ thống **Signly** chạy thông suốt hoàn toàn trên AWS qua HTTPS — từ đăng nhập Google với Cognito, nghe giọng đọc Polly/S3 cho tới dùng cử chỉ tay qua webcam ghép từ thành công mà không cần chạy bất kỳ server local nào.

* **Điều gì bạn nghĩ chương trình có thể cải thiện cho các khóa thực tập sinh sau?**  
  Ban tổ chức có thể bổ sung một **tài liệu ngắn tổng hợp các lỗi "kinh điển" khi triển khai AWS thực tế** (ví dụ: lỗi quyền `wafv2:CreateWebACL` trên gói CloudFront miễn phí, cách xử lý *Mixed Content* giữa HTTPS Amplify và EC2 HTTP, hoặc quy tắc `Allowed sign-out URLs` của Cognito) để các nhóm mới rút ngắn thời gian loay hoay khi ghép nối cuối kỳ. Ngoài ra, thêm một vài hoạt động giao lưu nhẹ đầu khóa cũng giúp các bạn sinh viên dễ kết nối với nhau hơn.

* **Nếu giới thiệu cho bạn bè, bạn có khuyên họ tham gia FCAJ không? Vì sao?**  
  **Chắc chắn có.** Vì FCAJ không dừng ở lý thuyết suông mà tạo điều kiện để sinh viên tự suy luận kiến trúc, tính toán chi phí, tự tay xử lý sự cố thật và hoàn thiện một sản phẩm đám mây hoàn chỉnh từ đầu đến cuối.

---

### Đề xuất & Mong muốn

* **Bạn có đề xuất gì để cải thiện trải nghiệm trong kỳ thực tập?**  
  Mong chương trình có thể bổ sung thêm một buổi thực hành ngắn nhập môn **Infrastructure as Code (AWS CDK / Terraform)** song song với hướng dẫn Console để các khóa sau sớm làm quen với việc dựng hạ tầng tự động.

* **Bạn có muốn tiếp tục tham gia chương trình này trong tương lai không?**  
  Có — em rất muốn tiếp tục tham gia các buổi chia sẻ cộng đồng, sự kiện kỹ thuật hoặc các chặng nâng cao của FCAJ để đào sâu thêm về kiến trúc AWS và học hỏi từ các anh/chị đi trước.

* **Góp ý khác (tự do chia sẻ):**  
  Em xin cảm ơn các anh/chị Mentor, đội ngũ Admin FCAJ và các thành viên trong nhóm đã đồng hành để tạo nên một kỳ thực tập 11 tuần rõ ràng, thực tế và nhiều kỷ niệm đáng nhớ.
