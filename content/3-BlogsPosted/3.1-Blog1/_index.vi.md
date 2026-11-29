---
title: "Blog 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
translationKey: "blog-1"
---

# AWS KMS CHO NGƯỜI MỚI: AI ĐƯỢC DÙNG KHÓA, VÀ DỮ LIỆU LỚN ĐƯỢC MÃ HÓA THẾ NÀO?

Bài viết làm rõ hai hiểu nhầm thường gặp khi bắt đầu với **AWS Key Management Service (KMS)**: cho rằng phải qua cả IAM policy lẫn key policy mới dùng được khóa, và gọi API `Encrypt` cho mọi loại dữ liệu. Dựa trên tài liệu chính thức của AWS, bài giúp người mới áp dụng nguyên tắc quyền tối thiểu và kiểm tra cấu hình khóa đúng cách.

**Các điểm chính cần biết:**

* **Key policy** là cách chính để kiểm soát truy cập KMS key; **IAM policy** chỉ có hiệu lực khi key policy cho phép rõ ràng.
* Nếu key policy thiếu statement cho phép dùng IAM policy, IAM policy dạng `Allow` không có tác dụng, nhưng IAM policy dạng `Deny` vẫn có hiệu lực.
* API `Encrypt` chỉ mã hóa tối đa **4.096 byte** mỗi lần; với dữ liệu lớn hơn cần dùng `GenerateDataKey` (**envelope encryption**).
* Xoay khóa tự động chỉ hỗ trợ **symmetric encryption key**; chu kỳ tùy chỉnh từ **90 đến 2.560 ngày**, và key ID, ARN, policy không đổi khi xoay.
* **Alias** là tên dễ nhớ cho khóa, không đổi tên được, và không nên chứa thông tin nhạy cảm.
* **CloudTrail** ghi lại các lời gọi API tới KMS; cần kiểm tra trail có đang ghi sự kiện KMS hay không.

Bài này hữu ích khi bạn mới dùng KMS và cần hiểu ai thật sự được dùng khóa, cũng như cách mã hóa dữ liệu lớn đúng cách, ví dụ dữ liệu lưu trên S3 hay RDS.

### Hình ảnh bài đăng

{{< blog-image file="blog1-aws-kms.png" alt="Ảnh chụp bài đăng Blog 1 về AWS KMS trên AWS Study Group VN" caption="Hình 3.1.1. Bài đăng Blog 1: AWS KMS cho người mới trên nhóm AWS Study Group VN." >}}

### Liên kết bài đăng

* **AWS Study Group VN | Facebook:** [Xem bài đăng gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2350072532424372)

---

### Nội dung chi tiết (Guide)

#### AWS KMS cho người mới: ai được dùng khóa, và dữ liệu lớn được mã hóa thế nào?

Khi bắt đầu với AWS Key Management Service (KMS), có hai hiểu nhầm dễ gặp: một là cho rằng phải qua cả IAM policy lẫn key policy mới dùng được khóa, hai là gọi API `Encrypt` cho mọi loại dữ liệu. Bài viết này làm rõ hai điều đó theo tài liệu chính thức của AWS, rồi đi qua xoay khóa, alias và giám sát bằng CloudTrail. Phạm vi không bao gồm chi phí, các loại khóa không đối xứng và grant.

##### 1. KMS đứng ở đâu trong luồng mã hóa

KMS giúp lưu trữ và quản lý khóa một cách an toàn, đồng thời tự động hóa quy trình **envelope encryption** cho dữ liệu. Envelope encryption là cách mã hóa dữ liệu bằng một **data key**, rồi mã hóa chính data key đó bằng một khóa khác.

##### 2. Dữ liệu lớn: Envelope Encryption

API `Encrypt` chỉ mã hóa tối đa **4.096 byte** mỗi lần gọi. Với dữ liệu lớn hơn, AWS hướng dẫn dùng `GenerateDataKey`:

* **Bước 1:** Gọi `GenerateDataKey`, KMS trả về một **plaintext data key** và một bản **data key đã mã hóa**.
* **Bước 2:** Dùng plaintext data key để mã hóa dữ liệu bên ngoài KMS, rồi xóa plaintext data key khỏi bộ nhớ.
* **Bước 3:** Lưu bản data key đã mã hóa cùng dữ liệu đã mã hóa. Khi cần đọc, gọi KMS để giải mã data key rồi giải mã dữ liệu.

*Lưu ý:* Không cần dùng `Encrypt` để mã hóa data key; `GenerateDataKey` đã trả sẵn bản mã hóa.

##### 3. Quyền truy cập: Key Policy là gốc, IAM Policy là tùy chọn

Hiểu nhầm hay gặp là *"phải qua cả hai lớp"*. Tài liệu AWS nói chính xác hơn:

* **Key policy** là cách chính để kiểm soát truy cập KMS key; mỗi key có đúng một key policy.
* **IAM policy** chỉ có hiệu lực khi key policy cho phép rõ ràng, thông qua statement cho phép dùng IAM policy. Key policy mặc định khi tạo bằng Console có sẵn statement này.
* Nếu thiếu statement đó, IAM policy dạng `Allow` không có tác dụng, nhưng IAM policy dạng `Deny` vẫn có hiệu lực.
* Khi key và principal cùng một AWS account, có thể chỉ dùng key policy để kiểm soát truy cập.
* Key policy mang tính **Regional**, còn IAM policy mang tính **toàn cầu (Global)**.

*Ý nghĩa thực tế:* Chỉ cấp quyền trong IAM là đủ nếu key policy đang bật IAM policy; ngược lại, admin IAM cũng không tự dùng được key nếu key policy không mở. AWS khuyến nghị chỉnh key policy mặc định theo nguyên tắc **quyền tối thiểu (least privilege)**.

##### 4. Xoay khóa (Key Rotation)

* Xoay khóa tự động là tùy chọn với **customer managed key**; **AWS managed key** luôn được AWS xoay mỗi năm.
* Mặc định khi bật, KMS tạo vật liệu khóa mới mỗi năm. Chu kỳ tùy chỉnh từ **90 đến 2.560 ngày**, và có thể xoay theo yêu cầu (**on-demand**).
* KMS giữ lại toàn bộ vật liệu khóa của key có nguồn `AWS_KMS`, nên dữ liệu mã hóa trước đó vẫn giải mã được; KMS tự chọn đúng phiên bản. **Key ID, ARN và policy không đổi** khi xoay.
* **Giới hạn:** Xoay tự động chỉ hỗ trợ **symmetric encryption key**. Không áp dụng cho asymmetric key, HMAC key, key dùng vật liệu tự nhập (*imported*) hay key trong *custom key store* — những loại này phải xoay thủ công.
* Kiểm tra trạng thái bằng `GetKeyRotationStatus`, xem lịch sử bằng `ListKeyRotations`.

##### 5. Alias: Tên dễ nhớ cho khóa

* **Alias** là tên thân thiện cho KMS key; tên alias duy nhất trong account và Region, và trong API luôn có tiền tố `alias/`.
* Alias là một tài nguyên độc lập, không phải thuộc tính của key; đổi alias trỏ sang key khác không cần sửa code.
* Không đổi được tên alias, chỉ được xóa rồi tạo lại. Không sửa được alias trên Console, phải dùng `UpdateAlias`.
* Alias không phải bí mật, nên **không đưa thông tin nhạy cảm** vào tên alias.

##### 6. Giám sát bằng CloudTrail

CloudTrail ghi lại mọi lời gọi API tới KMS, kể cả từ Console, SDK, CLI và CloudFormation. Có thể loại trừ sự kiện KMS khỏi một trail; cài đặt này loại trừ toàn bộ sự kiện KMS, không chọn riêng từng sự kiện được. Vì vậy khi rà soát, cần kiểm tra trail có đang bật ghi sự kiện KMS hay không.

##### 7. Kết luận

* Dùng `GenerateDataKey` cho dữ liệu lớn, không gọi `Encrypt` cho mọi thứ.
* Key policy là gốc kiểm soát truy cập; cần kiểm tra key policy có bật IAM policy hay không trước khi cấp quyền bằng IAM.
* Bật xoay khóa tự động với customer managed symmetric key, và nắm rõ loại key nào không được hỗ trợ.
* Kiểm tra trail CloudTrail có đang ghi sự kiện KMS.

##### Tài liệu tham khảo

1. AWS, *"AWS KMS cryptography essentials"*: <https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html>
2. AWS, *"Encrypt"*, AWS KMS API Reference: <https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html>
3. AWS, *"generate-data-key"*, AWS CLI Command Reference: <https://docs.aws.amazon.com/cli/latest/reference/kms/generate-data-key.html>
4. AWS, *"Key policies in AWS KMS"*: <https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html>
5. AWS, *"Default key policy"*: <https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html>
6. AWS, *"KMS key access and permissions"*: <https://docs.aws.amazon.com/kms/latest/developerguide/control-access.html>
7. AWS Prescriptive Guidance, *"Identity and access management best practices for AWS KMS"*: <https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-kms-best-practices/access.html>
8. AWS, *"Rotate AWS KMS keys"*: <https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html>
9. AWS, *"Enable automatic key rotation"*: <https://docs.aws.amazon.com/kms/latest/developerguide/rotating-keys-enable.html>
10. AWS, *"GetKeyRotationStatus"*, AWS KMS API Reference: <https://docs.aws.amazon.com/kms/latest/APIReference/API_GetKeyRotationStatus.html>
11. AWS, *"Aliases in AWS KMS"*: <https://docs.aws.amazon.com/kms/latest/developerguide/kms-alias.html>
12. AWS, *"Update aliases"*: <https://docs.aws.amazon.com/kms/latest/developerguide/alias-update.html>
13. AWS, *"Logging AWS KMS API calls with AWS CloudTrail"*: <https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html>
