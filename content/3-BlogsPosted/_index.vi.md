---
title: "Các bài blogs đã đăng"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3. </b> "
translationKey: "blogs-posted"
---

Danh sách 3 bài viết kỹ thuật được chia sẻ trên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) trong quá trình thực tập:

### [Blog 1 — AWS KMS cho người mới: Ai được dùng khóa, và dữ liệu lớn được mã hóa thế nào?](3.1-blog1/)
Làm rõ hai hiểu nhầm phổ biến khi bắt đầu với **AWS Key Management Service (KMS)**: cơ chế kiểm soát truy cập lấy **Key policy** làm gốc (thay vì bắt buộc qua cả IAM policy và Key policy), và lý do cần dùng **`GenerateDataKey` (envelope encryption)** thay vì gọi API `Encrypt` (giới hạn 4.096 byte) cho dữ liệu lớn, kèm hướng dẫn xoay khóa, alias và giám sát bằng **AWS CloudTrail**.

### [Blog 2 — Mastering AWS with Claude: Vì sao AI của bạn cần có bộ nhớ](3.2-blog2/)
Giải thích lý do một trợ lý AI chạy trong terminal cần tệp **memory/context** bằng Markdown đặt ngay tại thư mục gốc codebase để ghi sẵn chuẩn cloud, bảo mật và quy ước phát triển của tổ chức — giúp lập trình viên, đội DevOps và bảo mật nhận kết quả nhất quán, tự động hóa troubleshooting trên CI/CD và áp dụng nguyên tắc *guardrails* an toàn trên AWS.

### [Blog 3 — AWS Well-Architected Framework: Nền tảng cho một hệ thống cloud chuyên nghiệp *(bài của thành viên nhóm)*](3.3-blog3/)
Tổng hợp và tóm tắt bài viết của thành viên nhóm **Nguyễn Đình Đạt** về **6 trụ cột thiết kế của AWS Well-Architected Framework** (*Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability*) cùng các thực hành cốt lõi để định kỳ rà soát kiến trúc trên AWS.
