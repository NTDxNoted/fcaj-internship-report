---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Hoàn tất **Triển khai Idea dự án End-to-End — Phần 3**: xây dựng các màn hình Học từ vựng theo đợt 5 từ, Phát âm thanh trực tiếp từ **Amazon S3**, Thống kê/Bảng xếp hạng, trang Admin và màn chơi game cử chỉ bàn tay **MediaPipe Hands 60fps**.
* Thiết lập chặt chẽ bộ chọn chế độ chơi và các ràng buộc nghiệp vụ *Học trước khi chơi* (`CHECKPOINT` & `REVIEW`).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng danh sách chủ đề (`TopicListPage`), màn hình học từ vựng theo đợt 5 từ (`TopicLearningPage`) và trình phát âm thanh từ **Amazon S3 Presigned URL** (`VocabularyAudioPlayer`) | 09/11/2026 | 09/11/2026 | <https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| 3 | - *(Lên văn phòng AWS làm dự án)* Phát triển màn hình chơi game `GameSessionPage` tích hợp **MediaPipe Hands** trong Web Worker riêng: nhận diện cử chỉ chụm ngón (*pinch*) kéo thả ô chữ cái mượt 60fps qua webcam (kèm chế độ kéo chuột dự phòng) | 10/11/2026 | 11/11/2026 | <https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker> <br> <https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API> |
| 4 | - Xây dựng các trang Thống kê tiến độ (`Progress`), Chuỗi ngày học (`Streak`), Bảng xếp hạng (`Leaderboard`) và giao diện quản trị `ADMIN` (quản lý Topic, Vocabulary, Game Config, Users) | 11/11/2026 | 11/11/2026 | <https://reactrouter.com/> |
| 5 | - Tinh chỉnh bộ chọn chế độ chơi trên `TopicListPage` và thiết kế custom dropdown mở hướng lên trên (*upward listbox*) trong `TopicActionModal` <br> - Áp dụng ràng buộc nghiệp vụ: ẩn `REVIEW` khi `reviewUnlocked === false` và khóa `CHECKPOINT` kèm thông báo khi người học chưa học đủ 5 từ đầu (`furthestPosition < 5`) | 12/11/2026 | 12/11/2026 | <https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/listbox_role> |
| 6 | - **Ngày ôn tập & Ghép nối thử nghiệm toàn luồng End-to-End:** <br>&emsp; + Chạy thử trọn vòng từ tạo chủ đề/từ vựng ở trang Admin -> Học 5 từ -> Mở khóa Checkpoint -> Chơi game cử chỉ tay -> Ghi điểm lên Leaderboard | 13/11/2026 | 13/11/2026 | <https://react.dev/learn> |
| 7 | - **Tham gia Sự kiện 4 — Đưa ứng dụng AI từ Prototype lên Production (Văn phòng AWS TP.HCM):** <br>&emsp; + Nghe các anh/chị Admin FCAJ chia sẻ kinh nghiệm thực chiến chuyển đổi sản phẩm AI từ bản mẫu (*Prototype*) lên môi trường vận hành thật (*Production*) <br>&emsp; + Đúc kết 5 tiêu chí then chốt (*Model, Security, Reliability, Scalability, Cost Optimization*) để áp dụng trực tiếp vào giai đoạn kiểm thử & triển khai Tuần 10–11 | 14/11/2026 | 14/11/2026 | [Event 4](../../4-eventparticipated/4.4-event4/) |
| CN | - **Nghỉ Chủ nhật (Off):** Nghỉ ngơi chuẩn bị cho Tuần 10 tập trung check lỗi sâu và kiểm thử trước khi lên Production | 15/11/2026 | 15/11/2026 | - |

### Kết quả đạt được tuần 9:

* Hoàn thiện trọn vẹn tính năng End-to-End của ứng dụng **Signly**, nổi bật với cơ chế gắp thả ô chữ bằng cử chỉ tay qua webcam **MediaPipe 60fps** và luồng phát âm chuẩn từ **Polly/S3**.
* Áp dụng chính xác điều kiện mở khóa tiến trình học-chơi (`CHECKPOINT`, `REVIEW`) đồng bộ giữa Frontend và Backend, đồng thời tích lũy bài học đưa sản phẩm lên Production từ **Sự kiện 4** ngày `14/11/2026`.
