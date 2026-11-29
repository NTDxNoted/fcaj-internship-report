---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tập trung **Kiểm thử End-to-End & Rà soát / Sửa toàn bộ lỗi phát sinh** ở cả giao diện, âm thanh lẫn tích hợp đám mây trước khi chốt bản Production ở Tuần 11.
* Viết bộ kiểm thử tự động (Vitest), sao lưu toàn bộ cơ sở dữ liệu PostgreSQL (`wordmotion_backup.sql`) và kiểm tra thử trên môi trường AWS để bắt và xử lý dứt điểm các lỗi cấu hình thực tế (*Mixed Content, SPA Rewrite, Cognito Sign-out URL*).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Check & sửa lỗi âm thanh / điều hướng Game:** <br>&emsp; + Khắc phục lỗi bị ngắt âm thanh phát âm khi người chơi trả lời đúng chuyển từ nhanh (`useVocabularyAudio.ts`) và bổ sung tự làm mới S3 Presigned `audioUrl` khi thiếu/hết hạn (`vocabularyAudio.ts`) <br>&emsp; + Bổ sung nút *"Quay về danh sách chủ đề"* tại màn hình xin quyền camera (`CameraPermissionGate`) | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| 3 | - **Check & nâng cấp UX / hiển thị ảnh S3:** <br>&emsp; + Thay hộp thoại `window.confirm` gây khựng luồng webcam bằng hệ thống **Toast Notification** trực quan trong `GameSessionPage` <br>&emsp; + Hiển thị ảnh bìa chủ đề (`imageUrl` từ S3) trên `TopicCard` kèm cơ chế fallback về icon mặc định khi ảnh lỗi và xoay vòng màu pastel | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| 4 | - **Nghỉ giữa tuần (Off):** Tạm nghỉ 1 ngày giữa tuần để giữ đầu óc tỉnh táo trước đợt test tổng thể | 18/11/2026 | 18/11/2026 | - |
| 5 | - **Viết Unit / Integration Tests & Kiểm tra Build:** <br>&emsp; + Viết đầy đủ Vitest test cases cho các trường hợp khóa mode chơi, làm mới audio S3, thoát game bằng Toast và fallback ảnh `TopicCard` <br>&emsp; + Chạy kiểm tra linter `oxlint`, `tsc -b`, `vite build` và `mvnw package` sạch 100% lỗi | 19/11/2026 | 19/11/2026 | <https://vitest.dev/guide/> |
| 6 | - **Dựng thử nghiệm Staging trên AWS & Gỡ lỗi tích hợp thực tế:** <br>&emsp; + Phát hiện và xử lý lỗi trình duyệt chặn **Mixed Content** bằng cách bọc **CloudFront HTTPS Reverse Proxy** trước EC2 `:8080`, cấu hình SPA `200 Rewrite` trên Amplify <br>&emsp; + Bắt và sửa lỗi `400 Bad Request` của Cognito Hosted UI khi bấm Logout do lệch cấu hình `Allowed callback URLs` (`/callback`) và `Allowed sign-out URLs` (`/login`) | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html> <br> <https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html> |
| 7 | - Xuất bản sao lưu đầy đủ schema `public` của PostgreSQL (13 bảng, 503 dòng dữ liệu `INSERT INTO`, 16 khóa ngoại, 8 index, trigger và `setval` sequence) ra file `wordmotion_backup.sql` | 21/11/2026 | 21/11/2026 | <https://www.postgresql.org/docs/current/backup-dump.html> |
| CN | - **Nghỉ cuối tuần (Off):** Nghỉ Chủ nhật chuẩn bị cho Tuần 11 chốt bản Deploy Production và hoàn thiện Báo cáo dự án | 22/11/2026 | 22/11/2026 | - |

### Kết quả đạt được tuần 10:

* Phát hiện và sửa triệt để toàn bộ các lỗi khó trong quá trình chạy End-to-End: từ lỗi chuyển tiếp âm thanh, hết hạn S3 Presigned URL, trải nghiệm Toast cho đến lỗi *Mixed Content* và lỗi `400 Bad Request` khi đăng xuất Cognito trên môi trường thực.
* Vượt qua toàn bộ các bài kiểm thử tự động Vitest và lưu trữ an toàn bản sao lưu cơ sở dữ liệu `wordmotion_backup.sql` (~256 KB, 13 bảng).
