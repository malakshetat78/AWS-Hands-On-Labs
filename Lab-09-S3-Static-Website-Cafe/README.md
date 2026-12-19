# ☕ Creating a Static Website for the Café Using Amazon S3

![Café Website Architecture](./images/00-architecture.png)

## 📖 Introduction & Scenario

In this challenge lab, I built and deployed a publicly accessible static website for a local café using **Amazon Simple Storage Service (Amazon S3)**. Beyond basic hosting, I implemented AWS architectural best practices for **data protection**, **cost optimization**, and **disaster recovery (DR)**.

### 🎯 Objectives

* Host a static website using Amazon S3 and configure public read access via a Bucket Policy.
* Protect website assets against accidental overwrites and deletions using **S3 Versioning**.
* Optimize storage costs by implementing **S3 Lifecycle Rules** for noncurrent object versions.
* Implement a Disaster Recovery (DR) strategy using **S3 Cross-Region Replication (CRR)**.

---

## 🛠️ AWS Services Used

* **Amazon S3:** Static website hosting, object storage, versioning, lifecycle management, and Cross-Region Replication (CRR).
* **AWS IAM:** Utilized the `CafeRole` IAM role to grant Amazon S3 permissions to replicate objects across regions.

---

## 🚀 Step-by-Step Implementation

### Challenge 1: Launching a Static Website (Tasks 1–4)

#### 1. Creating the S3 Bucket & Enabling Static Website Hosting

* Created an S3 bucket named `cafe-website-malak-2026` in the **US East (N. Virginia) `us-east-1`** region with **Block all public access** disabled and ACLs enabled.

![S3 Bucket Created](./images/01-bucket-created.png)

* Enabled **Static website hosting** under the bucket's *Properties* tab and set `index.html` as the **Index document**.

![Static Website Hosting Enabled](./images/02-static-hosting-enabled.png)

#### 2. Uploading Website Assets & Testing Initial Access

* Uploaded the extracted website files (`index.html`, `css/styles.css`, and the `images/` folder) to the bucket.

![Files Uploaded Successfully](./images/03-files-uploaded.png)

* Accessing the S3 website endpoint before configuring permissions returned a **`403 Forbidden (AccessDenied)`** error, confirming that objects are private by default.

![403 Forbidden Error](./images/04-403-forbidden.png)

#### 3. Granting Public Read Access via Bucket Policy

* Added a Bucket Policy granting public read-only (`s3:GetObject`) access to all objects in `cafe-website-malak-2026` so that any newly uploaded café pastries/images are automatically accessible.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::cafe-website-malak-2026/*"
        }
    ]
}
```

![Bucket Policy Configuration](./images/05-bucket-policy.png)

* Verified that the Café website loaded successfully in the browser via the S3 website endpoint.

![Live Café Website](./images/06-live-website.jpg)

---

### Challenge 2: Protecting Website Data with Versioning (Task 5)

To prevent accidental overwrites or deletions as the café updates its menu:

1. Enabled **Bucket Versioning** on `cafe-website-malak-2026`.
2. Updated the embedded CSS colors inside `index.html` (`aquamarine` $\rightarrow$ `gainsboro`, `orange` $\rightarrow$ `cornsilk`) and re-uploaded the file.
3. Toggled **Show versions** in the S3 console to verify that both the original (`null`) and updated (`k8UQihi...`) versions of `index.html` are preserved.

![S3 Versioning Enabled](./images/07-versioning-two-versions.png)

---

### Challenge 3: Optimizing Storage Costs with Lifecycle Policies (Task 6)

To manage storage growth from older object versions, I configured two separate **S3 Lifecycle Rules** applied to the entire bucket:

1. **Rule 1 (`Move-Old-Versions-To-IA`):** Transitions noncurrent versions of objects to **S3 Standard-Infrequent Access (Standard-IA)** after **30 days**.

![Lifecycle Rule 1 Scope](./images/08-lifecycle-rule1-scope.png) ![Lifecycle Rule 1 Transition](./images/09-lifecycle-rule1-transition.png)

2. **Rule 2 (`Delete-Old-Versions`):** Permanently deletes noncurrent versions of objects after **365 days**.

![Lifecycle Rule 2 Expiration](./images/10-lifecycle-rule2-delete.png)

* Verified that both lifecycle rules are **Enabled** in the bucket's *Management* tab.

![Lifecycle Rules Summary](./images/11-lifecycle-rules-summary.png)

---

### Challenge 4: Disaster Recovery with Cross-Region Replication (Task 7)

To protect critical website files against regional outages, I configured **Cross-Region Replication (CRR)**:

1. Created a destination backup bucket named `cafe-website-backup-malak-2026` in a different region (**US West (Oregon) `us-west-2`**) with **Versioning enabled**.
2. Created a replication rule named `Cafe-Replication` on the source bucket (`us-east-1`) targeting the entire bucket, pointing to `cafe-website-backup-malak-2026`, and using the existing **`CafeRole`** IAM role.

![Replication Rule Name](./images/12-replication-rule-name.png) ![Replication Destination and IAM Role](./images/13-replication-destination-iam.png) ![Replication Rules Summary](./images/14-replication-rules-summary.png)

#### Testing Replication & Deletion Behavior

* Made a minor edit to `index.html` and uploaded it to the source bucket, creating a **3rd version**.

![Source Bucket 3 Versions](./images/15-source-3-versions.png)

* Confirmed that the new `index.html` version was automatically replicated to the destination bucket (`cafe-website-backup-malak-2026`).

![Destination Bucket Replicated](./images/16-destination-replicated.png)

* Deleted the latest version of `index.html` from the source bucket (`cafe-website-malak-2026`).

![Delete Object Status](./images/17-delete-object-status.png) ![Source Bucket After Deletion](./images/18-source-after-delete.png)

* Checked the destination bucket and confirmed that **`index.html` remained intact**—demonstrating that deleting a specific version in the source bucket does **not** delete the replicated copy in the destination bucket, providing strong protection against accidental or malicious deletions.

![Destination Bucket Intact](./images/19-destination-intact.png)

---

## ✅ Key Takeaways

* **Security by Default:** S3 buckets block public access by default; explicit Bucket Policies are required to serve public static websites.
* **Data Protection:** S3 Versioning protects against accidental overwrites and deletions, and can be further hardened with **MFA Delete**.
* **Cost Optimization:** Lifecycle rules automate transitioning older versions to cheaper storage classes (`Standard-IA`) and expiring them when no longer needed.
* **Disaster Recovery:** Cross-Region Replication (CRR) automatically copies new objects to another AWS Region and protects against accidental version deletions in the source bucket.