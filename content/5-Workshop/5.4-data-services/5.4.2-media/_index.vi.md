---
title: "Ảnh, Âm thanh S3 & Amazon Polly"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
translationKey: "workshop-5-4-2"
---

### 1. Kho lưu trữ riêng tư Amazon S3 (`wordmotion-topic-images`)

1. Tạo bucket **`wordmotion-topic-images`** tại `us-east-1` và bật toàn bộ **Block all public access**.
2. Phân tách tệp ứng dụng vào hai prefix chuẩn:
   * **`topic-images/`**: Ảnh minh họa chủ đề và từ vựng.
   * **`vocabulary-audio/`**: Tệp phát âm `.mp3` đã tổng hợp.
3. Cấu hình **CORS** trên bucket cho phép origin frontend tải trực tiếp qua **Presigned GET URL** có thời hạn **`15 phút`**:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedOrigins": [
      "https://main.d3ffvw6ykpsyix.amplifyapp.com",
      "http://localhost:3000"
    ],
    "MaxAgeSeconds": 3000
  }
]
```

{{< workshop-image file="5.4.2-s3-objects.png" alt="Các prefix topic-images/ và vocabulary-audio/ trên S3" caption="Hình 5.4.2.1. Tổ chức tệp ảnh và MP3 ứng dụng trong bucket wordmotion-topic-images." >}}

---

### 2. Tích hợp tổng hợp phát âm Amazon Polly (`Joanna`)

Khi Admin tạo/cập nhật từ vựng, Backend gọi AWS SDK **Amazon Polly (`SynthesizeSpeech`)** với cấu hình giọng đọc **`Joanna`**, engine **`Standard`**, định dạng **`MP3`**, sau đó lưu thẳng lên `vocabulary-audio/` trên S3. Khi Learner nhấn biểu tượng loa trên màn hình học hoặc game, trình duyệt phát lại tệp MP3 sẵn có thay vì gọi lại Polly, giúp triệt tiêu chi phí tổng hợp lặp lại.

{{< workshop-image file="5.4.2-polly.png" alt="Cấu hình giọng đọc Joanna trên Polly và nút phát âm trên giao diện" caption="Hình 5.4.2.2. Cấu hình tích hợp Amazon Polly (Joanna / Standard / MP3) và chức năng nghe phát âm trên sản phẩm." >}}
