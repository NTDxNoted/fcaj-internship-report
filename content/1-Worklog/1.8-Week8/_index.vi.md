---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tiếp tục **Triển khai Idea dự án End-to-End — Phần 2**: hoàn thiện các nghiệp vụ học tập, phiên chơi game, tính điểm bảng xếp hạng và quản trị Admin trên **Backend Spring Boot**.
* Tham gia **Sự kiện 3 — Buổi gặp gỡ & chia sẻ từ Giám đốc Công nghệ (Fireside Chat with Dr. Werner Vogels)** ngày `02/11/2026` tại Văn phòng AWS TP.HCM.
* Khởi tạo **Frontend Signly (`TypeScript + CSS + Vite`)**, xây dựng hệ thống thiết kế *Tactile 3D* và ghép nối luồng đăng nhập **Amazon Cognito + Google OAuth2 PKCE**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tham gia Sự kiện 3 — Gặp gỡ & Lắng nghe chia sẻ từ CTO (Fireside Chat with Dr. Werner Vogels)** tại Văn phòng AWS TP.HCM <br> - Phát triển các module `learning`, `progress` và `game` trên Backend: <br>&emsp; + Chia từ vựng theo từng đợt 5 từ tuần tự (`furthestPosition`, `reviewUnlocked`) <br>&emsp; + Xử lý khởi tạo/khôi phục phiên chơi (`FREE_PLAY`, `CHECKPOINT`, `REVIEW`) và chấm điểm lượt ghép từ | 02/11/2026 | 02/11/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) <br> <https://docs.spring.io/spring-data/jpa/reference/> |
| 3 | - *(Lên văn phòng AWS làm dự án)* Phát triển các module `streak`, `leaderboard` và `admin` trên Backend: <br>&emsp; + Tính chuỗi ngày học liên tiếp, bảng xếp hạng tuần (`weekly_scores`), cấu hình thông số game (có ghi audit) và khóa/mở tài khoản đồng bộ lên **Cognito** (`AdminDisableUser`) | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminDisableUser.html> |
| 4 | - **Nghỉ giữa tuần (Off):** Tạm nghỉ 1 ngày sau khi hoàn tất toàn bộ API phía Backend | 04/11/2026 | 04/11/2026 | - |
| 5 | - Khởi tạo dự án **Frontend Signly** (`React 19 + TypeScript + Vite`), dựng bộ màu thiết kế *Tactile 3D* và cấu hình `apiClient` (Axios interceptor tự động gắn Bearer Token & xử lý làm mới phiên khi gặp lỗi `401`) | 05/11/2026 | 05/11/2026 | <https://vite.dev/guide/> <br> <https://tanstack.com/query/latest/docs/framework/react/overview> |
| 6 | - **Phát triển Auth Frontend & Kiểm tra kết nối FE-BE:** <br>&emsp; + Xây dựng các màn hình Đăng ký, Xác nhận OTP, Đăng nhập, Quên mật khẩu và luồng **Google OAuth2 + PKCE (`S256`)** qua `/callback` <br>&emsp; + Test thông suốt luồng đăng nhập trên trình duyệt kết nối về Backend Spring Boot | 06/11/2026 | 06/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html> |
| 7 - CN | - **Nghỉ cuối tuần (Off):** Nghỉ ngơi trước tuần làm giao diện học từ và màn chơi cử chỉ tay MediaPipe | 07/11/2026 | 08/11/2026 | - |

### Kết quả đạt được tuần 8:

* Hoàn thành 100% các API nghiệp vụ phía **Backend Spring Boot** (12 package từ Auth, Học từ, Game, Streak/Leaderboard đến Admin).
* Dựng xong nền tảng **Frontend Signly** và kết nối thành công luồng đăng nhập chuẩn bảo mật **Cognito + Google OAuth2 PKCE** giữa trình duyệt và Backend.
