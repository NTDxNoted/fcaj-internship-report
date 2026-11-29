---
title: "Kiểm thử Lỗi, Phân quyền & Troubleshooting"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
translationKey: "workshop-5-7-2"
---

### 1. Kịch bản kiểm thử xác thực, phân quyền & dữ liệu đầu vào

```powershell
# Kiểm tra nhanh phản hồi 401 khi gọi endpoint bảo vệ không kèm Bearer JWT
curl.exe -4 -i https://dbnmkfeh4hw8u.cloudfront.net/api/topics

# Kiểm tra CORS Preflight OPTIONS khớp domain Amplify
curl.exe -4 -i -X OPTIONS https://dbnmkfeh4hw8u.cloudfront.net/api/auth/login `
  -H "Origin: https://main.d3ffvw6ykpsyix.amplifyapp.com" `
  -H "Access-Control-Request-Method: POST"
```

| Trường hợp kiểm thử | Mã phản hồi theo hợp đồng API |
| --- | --- |
| Gọi API bảo vệ thiếu hoặc sai chữ ký Bearer JWT | **`401 Unauthorized`** |
| Tài khoản vai trò `learner` truy cập endpoint dành riêng cho `admin` | **`403 Forbidden`** |
| Tài khoản có trạng thái local `BLOCKED` gọi API nghiệp vụ | **`403 Forbidden`** |
| Request thiếu hoặc sai định dạng trường dữ liệu bắt buộc | **`400 Bad Request`** |
| Truy cập phiên chơi / tài nguyên không thuộc quyền sở hữu | Từ chối truy cập, tuyệt đối không rò rỉ dữ liệu người học khác |

---

### 2. Minh chứng phản hồi `401 Unauthorized` & `403 Forbidden`

{{< workshop-image file="5.7.2-unauthorised.png" alt="Minh chứng phản hồi 401 khi thiếu hoặc sai JWT" caption="Hình 5.7.2.1. Phản hồi 401 Unauthorized khi gọi API bảo vệ không có JWT hợp lệ." >}}

{{< workshop-image file="5.7.2-forbidden.png" alt="Minh chứng phản hồi 403 khi vi phạm phân quyền Learner/Admin hoặc tài khoản BLOCKED" caption="Hình 5.7.2.2. Phản hồi 403 Forbidden khi kiểm tra phân quyền vai trò hoặc trạng thái tài khoản BLOCKED." >}}

---

### 3. Bài học xử lý sự cố thực tế trong quá trình triển khai (Troubleshooting)

1. **Chặn Mixed Content giữa Amplify (`https://`) và EC2 (`http://:8080`):** Giải quyết triệt để bằng lớp **Amazon CloudFront** HTTPS Reverse Proxy (`CachingDisabled`).
2. **Lỗi `404` khi tải lại trang con hoặc nhận callback `/callback` trên Amplify:** Xử lý bằng quy tắc SPA `200 (Rewrite)` về `/index.html`.
3. **Lỗi `400 Bad Request` khi đăng xuất Cognito Hosted UI:** Khắc phục bằng cách đồng bộ chính xác URL `/login` vào *Allowed sign-out URLs* của App Client.
4. **Presigned URL âm thanh hết hạn sau 15 phút:** Bổ sung cơ chế tự động gọi làm mới URL trên giao diện khi phát lại phiên học kéo dài.
