---
title: "Chức năng Learner, Admin & Đối chiếu RDS"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
translationKey: "workshop-5-7-1"
---

### 1. Luồng học từ vựng theo chủ đề (Learner)

Người học chọn chủ đề, học từng đợt 5 từ kèm hình ảnh minh họa (từ S3 `topic-images/`), phiên âm IPA, nghĩa tiếng Việt, nút phát âm MP3 (từ S3 `vocabulary-audio/`) và thanh tiến độ học tập.

{{< workshop-image file="5.7.1-learning.png" alt="Màn hình học từ vựng của Learner trên ứng dụng đã triển khai" caption="Hình 5.7.1.1. Màn hình học từ vựng kèm hình ảnh, phiên âm, phát âm MP3 và tiến độ trên sản phẩm." >}}

---

### 2. Ba chế độ chơi Game & Lịch sử phiên chơi

Sau khi học, người học luyện tập qua 3 chế độ **`CHECKPOINT`** (đánh giá đợt 5 từ và cộng điểm thưởng), **`FREE_PLAY`** (luyện tự do) và **`REVIEW`** (ôn tập). Lịch sử phiên chơi lưu đầy đủ mã phiên (`sessionId`), chế độ, trạng thái, số lượt trả lời và điểm đạt được.

{{< workshop-image file="5.7.1-game-history.png" alt="Màn hình kết quả và lịch sử phiên chơi đã lưu" caption="Hình 5.7.1.2. Chi tiết phiên chơi, chế độ và kết quả điểm số trên giao diện người dùng." >}}

---

### 3. Đối chiếu toàn vẹn dữ liệu trên RDS PostgreSQL

Đối chiếu cùng một `sessionId` trên giao diện với kết quả truy vấn chỉ đọc trên các bảng **`game_sessions`**, **`session_attempts`**, **`user_progress`** và **`weekly_scores`** trong `alphabet-lab-postgres` xác nhận dữ liệu được lưu bền vững và chính xác theo luật tính điểm.

{{< workshop-image file="5.7.1-rds-data.png" alt="Bản ghi game_sessions và session_attempts trên RDS khớp giao diện" caption="Hình 5.7.1.3. Bản ghi trong RDS PostgreSQL khớp trực tiếp với phiên chơi hiển thị trên giao diện." >}}

---

### 4. Quản trị cấu hình Game & Lịch sử Audit của Admin

Khi **Admin** cập nhật thông số trò chơi trên giao diện quản trị, hệ thống ghi nhận đầy đủ khóa cấu hình, giá trị trước/sau (*before/after*), người thực hiện và thời điểm vào bảng **`game_config_audits`**.

{{< workshop-image file="5.7.1-admin-audit.png" alt="Màn hình lịch sử thay đổi cấu hình của Admin trên giao diện quản trị" caption="Hình 5.7.1.4. Lịch sử thay đổi cấu hình game của Admin trên giao diện quản trị web." >}}

{{< workshop-image file="5.7.1-admin-audit-db.png" alt="Bản ghi đối chiếu trong bảng game_config_audits trên RDS PostgreSQL" caption="Hình 5.7.1.5. Bản ghi đối chiếu tương ứng trong bảng game_config_audits trên Amazon RDS PostgreSQL." >}}
