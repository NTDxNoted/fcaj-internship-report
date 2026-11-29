---
title: "Blog 2"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
translationKey: "blog-2"
---

# MASTERING AWS WITH CLAUDE: WHY YOUR AI NEEDS A MEMORY

Bài viết giải thích vì sao một trợ lý AI chạy trong terminal cần có **"bộ nhớ"** về môi trường của tổ chức — thường là một tệp Markdown đặt ở thư mục gốc của codebase chứa các quy tắc về cloud, bảo mật và chuẩn phát triển. Nhờ đó mọi developer trong nhóm gọi AI đều nhận được kết quả tuân thủ cùng một bộ quy tắc, thay vì phải giải thích lại kiến trúc mỗi ngày.

**Các điểm chính cần biết:**

* Tệp **context** ghi sẵn các quy tắc như Region mặc định, loại compute được dùng, cách lấy secret và nguyên tắc *least privilege* cho IAM.
* Với context này, AI có thể sinh ra cả code ứng dụng lẫn hạ tầng (**AWS CDK**) và test đã tuân thủ sẵn luật của nhóm.
* AI có thể chạy trong pipeline tự động (như **GitHub Actions**) để điều tra deployment thất bại bằng các thao tác chỉ đọc, rồi đề xuất bản sửa dưới dạng pull request.
* Có thể cấu hình **hook cục bộ** để chặn các lệnh nguy hiểm và cho AI audit các identity policy quá rộng; chặn theo chuỗi lệnh chỉ là một lớp phòng thủ, quyền IAM của role mới là ràng buộc chắc chắn.
* **Nguyên tắc an toàn:** Không dùng access key tĩnh, dùng credential tạm thời với *least privilege*; AI đề xuất, con người phê duyệt — AI không tự merge hay deploy lên production.

Bài này hữu ích với đội phát triển và DevOps đang dùng AI trong terminal trên AWS và muốn kết quả nhất quán, an toàn mà không phải lặp lại hướng dẫn mỗi ngày.

### Hình ảnh bài đăng

{{< blog-image file="blog2-claude-aws-memory.png" alt="Ảnh chụp bài đăng Blog 2 Mastering AWS with Claude trên AWS Study Group VN" caption="Hình 3.2.1. Bài đăng Blog 2: Mastering AWS with Claude trên nhóm AWS Study Group VN." >}}

### Liên kết bài đăng

* **AWS Study Group VN | Facebook:** [Xem bài đăng gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2351673822264243)

---

### Nội dung chi tiết (Guide)

#### Làm chủ AWS với Claude: Vì sao AI của bạn cần có bộ nhớ

##### Khái niệm cốt lõi: Cho AI một bộ nhớ lâu dài

**Context** là thách thức lớn nhất trong cloud engineering. Tổ chức của bạn không chỉ dùng *"cloud"* nói chung, mà dùng một phiên bản rất riêng và được tùy biến sâu.

Có thể toàn bộ hạ tầng của bạn phải viết bằng Terraform. Có thể access policy cấm tường minh wildcard. Có thể bạn bắt buộc gắn tag để theo dõi billing. Nếu ngày nào bạn cũng phải giải thích lại những điều này cho AI, bạn đang mất thời gian vô ích. Công bằng mà nói, các AI model thông thường không cố tình gây khó — chúng đơn giản là không có quyền truy cập vào môi trường của bạn.

Các **terminal-native agent** giải quyết việc này bằng một tệp memory cục bộ, thường là một tệp Markdown thuần nằm ngay ở thư mục gốc của codebase. Hãy xem tệp này như cuốn sổ tay onboarding cho nhân viên mới: AI đọc cuốn sổ tay này mỗi lần *"thức dậy"*.

Hãy hình dung tệp context của một dịch vụ thanh toán giả định. Nó chia làm ba nhóm quy tắc:

* **Môi trường cloud:** Dùng AWS, Region mặc định là `eu-central-1` (Frankfurt); compute chỉ dùng AWS Lambda với runtime `Node.js 20.x`, không đề xuất EC2 hay container; DynamoDB cho giao dịch, Redis để cache.
* **Bảo mật và tuân thủ:** Tuyệt đối không hardcode secret, mọi thứ lấy động từ AWS Parameter Store lúc runtime; IAM policy theo *least privilege* nghiêm ngặt, không dùng `"*"` cho resource hay action; mọi lưu lượng đi ra phải qua NAT Gateway.
* **Chuẩn phát triển:** Hạ tầng viết bằng **AWS CDK (TypeScript)**, không dùng Terraform; unit test bằng Jest, pull request phải đạt tối thiểu 90% coverage; có sẵn lệnh `build`, `test` và `synth` cho CI/CD.

Đây là loại tệp bạn đặt trong repo để thiết lập luật chơi. Bất kỳ developer nào trong nhóm gọi AI cũng sẽ nhận được kết quả tuân thủ đúng yêu cầu chặt chẽ của công ty — không còn phải nhập tay Region hay ngôn ngữ lập trình mỗi lần.

##### Developer thực sự dùng context-aware agent như thế nào

Trong thực tế, với một feature developer, phần logic ứng dụng thường là phần thú vị để viết. Phần boilerplate mới là phần mệt: nối event trigger, cấu hình quyền cloud, viết script deploy.

Ví dụ, bạn muốn xây một background worker xử lý file người dùng upload. Với AI thông thường, bạn xin code ứng dụng, rồi xin code hạ tầng, rồi mất cả tiếng để chắc chắn hai phần này khớp với nhau. Nếu bạn đã có terminal-based agent đọc tệp context, yêu cầu có thể rất ngắn: tạo một worker mới tên `"image-optimizer"`, kích hoạt mỗi khi có file mới vào bucket `raw-uploads`, nén ảnh, lưu vào bucket `processed-uploads`, ghi sự kiện vào bảng DynamoDB theo dõi, kèm đầy đủ AWS CDK stack và Jest test.

Nói đơn giản, bạn là người thiết kế. AI viết code TypeScript, tạo các bucket, viết access control theo *least privilege* và mock các cloud service để test cục bộ. Code sinh ra đã biết luật của bạn, nên dùng được ngay từ đầu.

##### Thực tế DevOps: Tự động hóa việc troubleshooting

Với đội vận hành và platform, phần tệ nhất của công việc không phải là xây dựng, mà là tìm ra vì sao mọi thứ đột nhiên ngừng chạy. Khi pipeline Continuous Integration (CI) lỗi, hoặc một cloud deployment bị kẹt trong vòng lặp rollback, kỹ sư thường phải bỏ hết việc đang làm, lần qua hàng trăm dòng log khó hiểu chỉ để phát hiện thiếu một biến môi trường.

Terminal-native AI có thể chạy trong các workflow tự động (như **GitHub Actions**) mà không cần con người can thiệp. Bạn có thể thiết lập để nó tự kích hoạt khi một deployment thất bại. Thay vì gọi một kỹ sư dậy lúc 2 giờ sáng, pipeline có thể giao cho AI vào kiểm tra.

Một workflow gỡ lỗi tự động thường có các bước sau: khi workflow `"Production Deployment"` kết thúc với kết quả thất bại, một job điều tra được khởi chạy. Job checkout code, đăng nhập vào AWS bằng một role dành riêng cho việc gỡ lỗi, rồi giao cho AI bốn việc: lấy các CloudFormation stack event mới nhất của stack production, lấy log CloudWatch của function triển khai trong 20 phút gần nhất, xác định chính xác resource gây ra rollback (ví dụ lỗi permission boundary của IAM, timeout hay thiếu parameter), và tạo một pull request chứa bản sửa cùng lời giải thích dễ hiểu về nguyên nhân.

AI chạy các lệnh chỉ đọc, diễn giải các thông báo lỗi khó hiểu và đưa ra bản sửa. Kỹ sư vẫn là người quyết định cuối cùng, nhưng phần việc điều tra nhọc nhằn đã được làm sẵn.

##### Dịch chuyển bảo mật sang trái (Shifting Security Left)

Đội bảo mật thường bị gọi là *"Department of No"*, vì họ hay phát hiện cấu hình sai ở tận cuối quy trình phát triển. Terminal AI thay đổi điều này: nó là một *"chó giữ nhà"* bảo mật chạy cục bộ. AI hiểu cả logic ứng dụng lẫn hạ tầng cloud, nên có thể phát hiện các mẫu rủi ro ngay trước khi code được gửi lên.

Bạn có thể cấu hình các **hook cục bộ** để chặn lệnh trước khi chúng chạy. Ví dụ, đặt một quy tắc chặn các lệnh xóa hạ tầng hàng loạt như `terraform destroy` hay xóa đệ quy một S3 bucket, kèm thông báo lỗi nói rõ rằng các lệnh phá hủy bị tắt trong dự án này và phải thực hiện thủ công qua Console với bước phê duyệt thứ hai. Nhờ vậy AI khó vô tình xóa một database hay storage bucket, bất kể người dùng ra prompt gì.

Bạn cũng có thể viết script để AI chạy các đợt audit tự động quy mô lớn — chẳng hạn một vòng lặp cho AI duyệt qua codebase, xem từng identity policy và đánh dấu mọi quyền cho phép truy cập tất cả resource. Việc này có thể rút ngắn đáng kể một đợt audit thủ công vốn kéo dài nhiều tuần.

##### Chatbot thông thường và Terminal Agent

Nếu bạn vẫn còn phân vân, đây là những khác biệt chính:

* **Nhận biết (Awareness):** AI trên trình duyệt chỉ biết những gì bạn gõ vào khung chat; terminal-native agent đọc được cây thư mục, tệp cấu hình và script.
* **Khả năng hành động (Actionability):** AI trên trình duyệt đưa đoạn code để bạn copy-paste; terminal-native agent chạy lệnh shell, định dạng tệp và chạy bộ test.
* **Tính nhất quán (Consistency):** AI trên trình duyệt buộc bạn giải thích lại kiến trúc mỗi ngày; terminal-native agent tự kế thừa các luật Markdown bền vững của nhóm.
* **Xử lý sự cố (Troubleshooting):** AI trên trình duyệt đòi bạn tự dán log lỗi vào chat; terminal-native agent có thể tự truy vấn cloud API để tìm log lỗi.

##### Dựng rào bảo vệ (Guardrails)

Đây là công nghệ mạnh, nhưng cần thực tế về an toàn: bạn đang trao cho một hệ thống tự động quyền truy cập vào terminal và có thể cả môi trường cloud. Nếu quyết định áp dụng, có một vài nguyên tắc phải tuân thủ bằng mọi giá:

1. **Tuyệt đối không dùng access key tĩnh, tồn tại lâu dài.** Luôn dùng credential tạm thời, tự xoay vòng, gắn với IAM role có *least privilege* chặt chẽ.
2. **AI không được có quyền tự merge code của mình hay deploy thẳng lên production.** AI đề xuất giải pháp, con người phê duyệt.

##### Ý chính cần nhớ

* **Memory beats intelligence:** Một AI kém mạnh hơn một chút nhưng biết chính xác VPC AWS của bạn được bố trí ra sao hữu ích hơn nhiều so với một AI siêu thông minh nhưng nghĩ bạn đang xây một ứng dụng mẫu chung chung.
* **Boilerplate is for bots:** Đừng viết tay IAM policy và phần scaffolding cloud cơ bản nữa. Để context-aware agent lo phần *"đường ống"*, bạn tập trung vào business logic.
* **Automate the triage:** Pipeline CI/CD không nên chỉ báo rằng deployment thất bại. Pipeline có AI agent có thể tìm trong cloud log, xác định root cause và viết bản sửa.
* **Security must be proactive:** Các pre-execution hook và audit tự động giúp phát hiện cấu hình AWS sai rõ ràng ngay trong terminal, trước khi chúng thành vấn đề lớn cho đội bảo mật.

##### Kết luận

Thời kỳ copy-paste cùng một đoạn code chung chung từ một tab trình duyệt đã qua. Đưa AI vào thẳng terminal và trao cho nó bộ nhớ bền vững về hạ tầng của mình giúp xóa đi *"thuế trang giấy trắng"* (*blank slate tax*). Nó giúp developer đi nhanh hơn, giúp đội DevOps giải quyết nhanh các sự cố AWS phức tạp, và cho đội bảo mật một cơ chế chủ động để phát hiện lỗ hổng sớm.

Suy cho cùng, tạo và mở rộng ứng dụng trên cloud đã đủ phức tạp. Một trợ lý số thực sự nhớ cách môi trường của bạn vận hành không còn là thứ xa xỉ, mà là cách nhanh nhất, thông minh nhất để thiết kế phần mềm bền vững.
