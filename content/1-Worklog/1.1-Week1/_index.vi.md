---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Nắm rõ quy chế làm việc, lộ trình học tập và kết nối với các thành viên nhóm trong chương trình **First Cloud AI Journey** (sau thông báo định hướng ngày 11/09/2026).
* Đăng ký tài khoản **AWS Free Plan**, thiết lập bảo mật MFA cho Root User và hoàn thành **5 nhiệm vụ khởi đầu (Explore AWS)** trải đều trong 3 ngày để nhận thêm **\$100 AWS Credit** (nâng tổng hạn mức lên **\$200 Credit**).
* Rèn thói quen kiểm soát chi phí ngay từ đầu và dọn dẹp tài nguyên thử nghiệm sau mỗi thao tác.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc kỹ nội quy chương trình FCAJ và thống nhất kênh trao đổi với nhóm <br> - Đăng ký tài khoản **AWS Free Plan** (nhận \$100 credit khởi tạo) <br> - Bật xác thực đa yếu tố (**MFA**) cho tài khoản Root để bảo vệ quyền quản trị | 14/09/2026 | 14/09/2026 | <https://aws.amazon.com/free/> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html> |
| 3 | - Làm nhiệm vụ nhận \$100 credit trong mục **Explore AWS** (Ngày 1/3 — 2 task đầu): <br>&emsp; + **Task 1 (AWS Budgets - \$20):** Tạo ngân sách theo dõi chi phí và bật cảnh báo qua email khi vượt ngưỡng <br>&emsp; + **Task 2 (Amazon EC2 - \$20):** Khởi tạo thử 1 máy ảo Linux cơ bản, kiểm tra trạng thái chạy rồi **Terminate** ngay để không tốn credit | 15/09/2026 | 15/09/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html> <br> <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| 4 | - Tiếp tục chuỗi nhiệm vụ **Explore AWS** (Ngày 2/3 — 2 task tiếp theo): <br>&emsp; + **Task 3 (AWS Lambda - \$20):** Tạo hàm Serverless cơ bản kèm Function URL và gọi thử trên trình duyệt <br>&emsp; + **Task 4 (Amazon Bedrock - \$20):** Mở Bedrock Playground, chọn Foundation Model và gửi prompt sinh phản hồi thử nghiệm | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html> <br> <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> |
| 5 | - Hoàn tất nhiệm vụ **Explore AWS** (Ngày 3/3 — task cuối): <br>&emsp; + **Task 5 (Amazon RDS - \$20):** Khởi tạo thử DB instance mẫu theo hướng dẫn để hoàn thành mốc thứ 5 <br>&emsp; + Xóa ngay RDS instance và snapshot thử nghiệm sau khi hệ thống ghi nhận hoàn thành để tránh trừ phí lưu trữ ngầm | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html> |
| 6 | - **Ôn tập & Kiểm tra cuối tuần:** <br>&emsp; + Mở trang **Billing & Cost Management -> Credits** kiểm tra đủ \$200 credit (\$100 đăng ký + 5 x \$20 nhiệm vụ) <br>&emsp; + Cài đặt **AWS CLI v2** trên máy cá nhân và ghi chép quy trình kiểm tra tài nguyên tồn đọng cuối mỗi buổi học | 18/09/2026 | 18/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html> <br> <https://cloudjourney.awsstudygroup.com/> |
| 7 - CN | - **Nghỉ ngơi cuối tuần:** Tạm nghỉ để giữ nhịp độ thoải mái trước khi bước vào tuần học lý thuyết từng dịch vụ | 19/09/2026 | 20/09/2026 | - |

### Kết quả đạt được tuần 1:

* Tạo thành công tài khoản **AWS Free Plan**, kích hoạt bảo mật MFA cho Root User và nắm rõ cơ chế tự bảo vệ không phát sinh cước ngoài ý muốn của gói Free Plan.
* Hoàn thành trọn vẹn **5 nhiệm vụ khởi đầu** (*AWS Budgets, Amazon EC2, AWS Lambda, Amazon Bedrock, Amazon RDS*) trong 3 ngày với nhịp độ vừa phải, tích lũy đủ **\$100 credit thưởng** (tổng cộng **\$200 AWS Credits** cho quá trình học và làm dự án).
* Cài đặt sẵn sàng công cụ **AWS CLI v2** và hình thành thói quen kiểm tra mục *Bills / Credits* cũng như xóa sạch máy ảo, database thử nghiệm ngay sau khi thực hành xong.
