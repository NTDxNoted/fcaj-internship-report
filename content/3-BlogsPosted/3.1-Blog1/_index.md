---
title: "Blog 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
translationKey: "blog-1"
---

# AWS KMS FOR BEGINNERS: WHO CAN USE A KEY, AND HOW IS LARGE DATA ENCRYPTED?

This post clears up two common misconceptions when starting with **AWS Key Management Service (KMS)**: assuming you must pass both an IAM policy and a key policy to use a key, and calling the `Encrypt` API for every payload regardless of size. Grounded in official AWS documentation, it helps newcomers apply least-privilege access and validate key configurations properly.

**Key points to know:**

* A **key policy** is the primary way to control access to a KMS key; **IAM policies** only take effect when the key policy explicitly enables them.
* If the key policy lacks the statement enabling IAM policies, IAM `Allow` policies have no effect — however, IAM `Deny` policies still apply.
* The `Encrypt` API encrypts at most **4,096 bytes** per call; larger data requires `GenerateDataKey` (**envelope encryption**).
* Automatic key rotation only supports **symmetric encryption keys**; custom rotation periods range from **90 to 2,560 days**, and the key ID, ARN, and policy remain unchanged upon rotation.
* An **alias** is a friendly name for a key, cannot be renamed in place, and should never contain sensitive information.
* **AWS CloudTrail** logs API calls to KMS; always verify whether your trail is configured to capture KMS events.

This article is useful when you are new to KMS and need to know who can truly use a key as well as how to encrypt large datasets properly (for example, data stored in Amazon S3 or Amazon RDS).

### Post Screenshot

{{< blog-image file="blog1-aws-kms.png" alt="Screenshot of Blog 1 on AWS KMS posted in AWS Study Group VN" caption="Figure 3.1.1. Blog 1 post: AWS KMS for Beginners on AWS Study Group VN." >}}

### Post Link

* **AWS Study Group VN | Facebook:** [View the original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2350072532424372)

---

### Detailed Guide

#### AWS KMS for Beginners: Who Can Use a Key, and How Is Large Data Encrypted?

When getting started with AWS Key Management Service (KMS), two misunderstandings come up frequently: assuming every request must satisfy both an IAM policy and a key policy, and calling the `Encrypt` API for all data. This guide clarifies both topics according to official AWS documentation, then walks through key rotation, aliases, and auditing with CloudTrail. Pricing, asymmetric keys, and grants are outside the scope of this post.

##### 1. Where KMS Fits in the Encryption Flow

KMS securely stores and manages cryptographic keys while automating **envelope encryption** for data. Envelope encryption encrypts your data using a **data key**, then encrypts that data key itself under another key.

##### 2. Large Data: Envelope Encryption

The `Encrypt` API handles at most **4,096 bytes** per call. For larger payloads, AWS recommends `GenerateDataKey`:

* **Step 1:** Call `GenerateDataKey`; KMS returns both a **plaintext data key** and an **encrypted copy of the data key**.
* **Step 2:** Encrypt your data outside KMS using the plaintext data key, then immediately wipe the plaintext data key from memory.
* **Step 3:** Store the encrypted data key alongside the encrypted data. When decrypting later, ask KMS to decrypt the data key first, then decrypt your data locally.

*Note:* You do not need to call `Encrypt` to protect the data key — `GenerateDataKey` already returns the encrypted copy.

##### 3. Access Control: Key Policy Is Primary, IAM Policy Is Optional

A frequent myth is *"you must pass both layers"*. AWS documentation states the exact model:

* The **key policy** is the primary mechanism controlling access to a KMS key; every key has exactly one key policy.
* **IAM policies** take effect only when the key policy explicitly allows them via a statement delegating permission to IAM policies. The default key policy created in the Console includes this statement.
* Without that statement, IAM `Allow` statements do nothing, whereas IAM `Deny` statements still take effect.
* When the key and the principal belong to the same AWS account, you can control access solely through the key policy.
* Key policies are **Regional**, while IAM policies are **Global**.

*Practical takeaway:* Granting access in IAM works only if the key policy enables IAM policies; conversely, even an IAM administrator cannot use a key if the key policy does not permit it. AWS recommends tailoring the default key policy to follow **least privilege**.

##### 4. Key Rotation

* Automatic rotation is optional for **customer managed keys**; **AWS managed keys** are always rotated annually by AWS.
* When enabled, KMS generates new cryptographic key material every year by default. Custom intervals can be set from **90 to 2,560 days**, and **on-demand** rotation is also supported.
* KMS retains all previous key material for keys with `AWS_KMS` origin, so previously encrypted data remains decryptable automatically. The **key ID, ARN, and key policy do not change** during rotation.
* **Limitations:** Automatic rotation supports **symmetric encryption keys** only. It does not apply to asymmetric keys, HMAC keys, keys with imported key material, or keys in custom key stores — those must be rotated manually.
* Check rotation status with `GetKeyRotationStatus` and inspect history with `ListKeyRotations`.

##### 5. Aliases: Friendly Names for Keys

* An **alias** is a human-friendly name for a KMS key, unique within an account and Region, and prefixed with `alias/` in API calls.
* An alias is an independent resource rather than a property of the key; repointing an alias to a new key requires no application code changes.
* You cannot rename an alias — you must delete and recreate it. Updating an alias target cannot be done directly in the Console and requires `UpdateAlias`.
* Aliases are not secrets, so **never embed sensitive data** in an alias name.

##### 6. Auditing with AWS CloudTrail

CloudTrail records all KMS API calls made from the Console, SDKs, CLI, and CloudFormation. While KMS events can be excluded from a trail, that setting excludes **all** KMS events rather than individual operations. During audits, always verify that your CloudTrail trail is actively logging KMS events.

##### 7. Conclusion

* Use `GenerateDataKey` for large payloads instead of calling `Encrypt` everywhere.
* Treat the key policy as the root of access control; verify whether it enables IAM policies before relying on IAM permissions.
* Enable automatic key rotation for customer managed symmetric keys and be aware of unsupported key types.
* Verify that your CloudTrail trail records KMS events.

##### References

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
