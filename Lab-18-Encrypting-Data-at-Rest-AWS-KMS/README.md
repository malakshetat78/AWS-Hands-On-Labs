# 🔒 Guided Lab: Encrypting Data at Rest by Using AWS Encryption Options

![Final Encryption Architecture](./images/00-final-architecture.png)

## 📖 Introduction

In this guided lab, I explored AWS data-at-rest encryption mechanisms across storage services and audited cryptographic operations using **AWS CloudTrail**.

First, I reviewed default server-side encryption (**SSE-S3**) on an **Amazon S3** bucket and verified transparent decryption when accessing objects via public URLs. Next, I created a symmetric customer managed key (`MyKMSKey`) in **AWS Key Management Service (AWS KMS)**, used it to encrypt a new **Amazon EBS** data volume attached to an **Amazon EC2** instance, tested key lifecycle enforcement by disabling and re-enabling the key, audited KMS API calls (`DisableKey`, `EnableKey`, `CreateGrant`) in **AWS CloudTrail**, and configured automatic annual key rotation.

### 🎯 Objectives

* Verify default **SSE-S3** encryption on Amazon S3 buckets and objects.
* Create a symmetric customer managed **AWS KMS** key (`MyKMSKey`) with administrative and usage permissions.
* Provision and attach a KMS-encrypted **Amazon EBS** volume (`1 GiB`) to an existing EC2 instance (`LabInstance`).
* Test cryptographic access control by disabling `MyKMSKey` and observing the expected volume attachment failure, then re-enabling the key.
* Audit AWS KMS API calls in **AWS CloudTrail Event History** and enable **365-day automatic key rotation**.

### 🏗️ Starting Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **AWS Key Management Service (AWS KMS):** Customer managed symmetric key (`MyKMSKey`) creation, key state management (Disable/Enable), and automatic annual key rotation.
* **Amazon S3:** Default Server-Side Encryption with Amazon S3 managed keys (`SSE-S3`).
* **Amazon EC2 & Amazon EBS:** Encrypted EBS data volume creation and attachment to `LabInstance`.
* **AWS CloudTrail:** Event history auditing for KMS API operations (`kms.amazonaws.com`).

---

## 🚀 Step-by-Step Implementation

### Task 1: Reviewing Default Encryption in Amazon S3

1. Uploaded `clock.png` to the `imagebucket` S3 bucket with public-read access enabled and confirmed **Server-side encryption with Amazon S3 managed keys (SSE-S3)** was automatically applied at rest.

![S3 Object Uploaded](./images/01-s3-upload-succeeded.png)

2. Opened the object's public **Object URL** in the browser, confirming that Amazon S3 transparently decrypts SSE-S3 objects upon authorized retrieval.

![S3 Object Transparently Decrypted](./images/02-s3-clock-image.png)

---

### Task 2: Creating an AWS KMS Customer Managed Key

1. Navigated to **AWS KMS** $\rightarrow$ **Customer managed keys** $\rightarrow$ **Create key**.
2. Created a **Symmetric** 256-bit encryption key named **`MyKMSKey`** (`b34ed204-37f6-4a0e-999f-2f66d85a1af1`), assigning the `voclabs` role as both Key Administrator and Key User.

![MyKMSKey Created](./images/03-kms-key-created.png)

---

### Task 3: Creating & Attaching an Encrypted EBS Volume

1. Created a **`1 GiB`** `gp3` EBS volume (`vol-069591b5d8b92d9e9`) in the same Availability Zone (`us-east-1b`) as `LabInstance`, enabling encryption with **`MyKMSKey`**.

![Encrypted EBS Volume Created](./images/04-encrypted-ebs-created.png)

2. Attached the encrypted volume to **`LabInstance`** (`/dev/sdf`) and verified in the EC2 **Storage** tab that both the unencrypted `8 GiB` root volume (`/dev/xvda`) and the encrypted `1 GiB` data volume (`/dev/sdf`) were attached.

![Attach EBS Volume to LabInstance](./images/05-attach-ebs-volume.png) ![EC2 Storage Tab Showing Both Volumes](./images/06-ec2-storage-volumes.png)

---

### Task 4: Disabling & Re-enabling the KMS Key

1. **Disabled `MyKMSKey`:** Set `MyKMSKey` status to **Disabled** in the AWS KMS console.

![MyKMSKey Disabled](./images/07-kms-key-disabled.png)

2. **Detached & Attempted Re-attach:** Detached `vol-069591b5d8b92d9e9` so EC2 cleared the cached plaintext data key from memory, then attempted to re-attach it—resulting in the expected error: *"The encrypted volume was unable to access the KMS key."*

![Volume Detached](./images/08-ebs-detached.png) ![Attach Failed While Key Disabled](./images/09-ebs-attach-failed.png)

3. **Re-enabled `MyKMSKey` & Re-attached Volume:** Re-enabled `MyKMSKey` in KMS and successfully re-attached the encrypted EBS volume to `LabInstance`.

![MyKMSKey Re-enabled](./images/10-kms-key-enabled.png) ![Volume Successfully Re-attached](./images/11-ebs-reattached.png)

---

### Tasks 5 & 6: Auditing KMS Events in CloudTrail & Enabling Key Rotation

1. **CloudTrail Event History:** Filtered events by `Event source = kms.amazonaws.com` to inspect cryptographic API calls including `CreateGrant`, `DisableKey`, and `EnableKey`.

![CloudTrail KMS Event History](./images/12-cloudtrail-kms-events.png)

2. **Automatic Key Rotation:** Enabled **Automatically rotate this KMS key every year** (`365`-day rotation period) under the **Key material and rotations** tab of `MyKMSKey`.

![Automatic Key Rotation Enabled](./images/13-kms-key-rotation.png)

---

## ✅ Key Takeaways

* **Envelope Encryption in Action:** When attaching an encrypted EBS volume, EC2 uses AWS KMS (`CreateGrant` and `Decrypt` API calls) to decrypt the volume's data key and caches it in memory until the volume is detached.
* **Cryptographic Kill Switch:** Disabling a Customer Managed Key in **AWS KMS** immediately prevents AWS services from decrypting data keys for new attachments or mounts, providing centralized access revocation.
* **Compliance & Auditing:** Combining **AWS CloudTrail** event history with **365-day automatic KMS key rotation** ensures full visibility and compliance for data-at-rest encryption.