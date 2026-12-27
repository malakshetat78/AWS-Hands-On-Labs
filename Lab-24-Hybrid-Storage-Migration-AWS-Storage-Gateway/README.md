# 🗄️ Guided Lab: Configuring Hybrid Storage and Migrating Data with AWS Storage Gateway S3 File Gateway

![Hybrid Storage Architecture](./images/00-architecture.png)

## 📖 Introduction

In this guided lab, I implemented a hybrid cloud storage and multi-region disaster recovery solution using **AWS Storage Gateway (Amazon S3 File Gateway)** and **Amazon S3 Cross-Region Replication (CRR)**.

I provisioned a primary S3 bucket in `us-east-1` and a secondary S3 bucket in `us-west-2` with versioning and automated Cross-Region Replication (`crr-full-bucket`). I then deployed and activated an **S3 File Gateway** appliance on Amazon EC2 with a `150 GiB` local cache disk, created an **NFS file share**, mounted it on a simulated on-premises Linux server (`On-Prem Linux Server`), and migrated 20 dataset files seamlessly into Amazon S3—verifying automatic replication across AWS Regions.

### 🎯 Objectives

* Create primary (`us-east-1`) and secondary (`us-west-2`) **Amazon S3** buckets with Bucket Versioning enabled.
* Configure **S3 Cross-Region Replication (CRR)** (`crr-full-bucket`) to replicate all uploaded objects automatically across Regions.
* Deploy, activate, and configure an **Amazon S3 File Gateway** virtual appliance on EC2 with a `150 GiB` cache volume.
* Provision an **NFS file share** backed by the primary S3 bucket and mount it to an on-premises Linux server.
* Migrate on-premises data (`/media/data/*.png`) via NFS and verify presence in both the primary and secondary replicated S3 buckets.

---

## 🛠️ AWS Services Used

* **AWS Storage Gateway (S3 File Gateway):** Bridges on-premises NFS clients with Amazon S3 object storage using local disk caching (`150 GiB`).
* **Amazon S3 (CRR & Versioning):** Stores migrated objects in `us-east-1` (`malak-hybrid-primary-2026`) and replicates them asynchronously to `us-west-2` (`malak-hybrid-secondary-2026`).
* **Amazon EC2:** Hosts both the `File Gateway Appliance` (`m5.xlarge`) and the simulated `On-Prem Linux Server` (`t3.micro`).
* **AWS Systems Manager (Session Manager):** Provides secure terminal access to the on-premises Linux instance for NFS mounting and data migration.
* **AWS IAM:** Uses `S3-CRR-Role` for cross-region replication and `FgwRole` for File Gateway S3 access.

---

## 🚀 Step-by-Step Implementation

### Tasks 1 & 2: Reviewing Architecture & Creating Primary/Secondary S3 Buckets

1. Created the primary source bucket **`malak-hybrid-primary-2026`** in **US East (N. Virginia) `us-east-1`** with **Bucket Versioning** enabled.

![Primary S3 Bucket Created](./images/01-primary-bucket-created.png)

2. Created the secondary destination bucket **`malak-hybrid-secondary-2026`** in **US West (Oregon) `us-west-2`** with **Bucket Versioning** enabled.

![Secondary S3 Bucket Created](./images/02-secondary-bucket-created.png)

---

### Task 3: Enabling Cross-Region Replication (CRR)

1. Configured replication rule **`crr-full-bucket`** on `malak-hybrid-primary-2026` targeting **`malak-hybrid-secondary-2026`** in `us-west-2` using IAM role **`S3-CRR-Role`**.

![CRR Destination Configuration](./images/03-crr-destination-config.png) ![CRR Rule Enabled](./images/04-crr-rule-enabled.png)

2. Uploaded a test file to the primary bucket and verified it was automatically replicated to `malak-hybrid-secondary-2026` in `us-west-2`.

![Test File Uploaded to Primary Bucket](./images/05-crr-test-upload.png) ![Test File Replicated to Secondary Bucket](./images/06-crr-test-replicated.png)

---

### Task 4: Deploying the S3 File Gateway & Creating an NFS File Share

1. Launched the **`File Gateway Appliance`** (`m5.xlarge`) in `On-Prem-VPC` (`On-Prem-Subnet`) with an additional `150 GiB` EBS volume for local cache storage, waiting until `3/3 checks passed`.

![File Gateway Appliance & On-Prem Server Running](./images/07-ec2-instances-running.png)

2. Activated the gateway using its Public IPv4 address, allocated the `150 GiB` local cache disk, and verified **`File Gateway` (`sgw-F75FE99F`)** status changed to **`Running`**.

![File Gateway Running](./images/08-file-gateway-running.png)

3. Created an **NFS file share** (`share-58D15D33`) connected to **`malak-hybrid-primary-2026`** using the `FgwRole` IAM role.

![NFS File Share Created](./images/09-nfs-file-share-created.png)

---

### Tasks 5 & 6: Mounting the NFS Share & Migrating Data to AWS

1. Connected to the **On-Prem Linux Server** via **AWS Systems Manager Session Manager**, created `/mnt/nfs/s3`, mounted the NFS share (`sudo mount -t nfs -o nolock,hard 10.10.1.60:/malak-hybrid-primary-2026 /mnt/nfs/s3`), verified the `8.0E` mount point via `df -h`, and copied all `20` PNG files from `/media/data/` into `/mnt/nfs/s3`.

![Linux NFS Mount & Data Migration](./images/10-linux-nfs-mount-copy.png)

2. Verified in the **Amazon S3** console that all `20` migrated PNG files (plus the initial CRR test file, totaling `21` objects) appeared in **`malak-hybrid-primary-2026`** (`us-east-1`) and were automatically replicated to **`malak-hybrid-secondary-2026`** (`us-west-2`).

![Migrated Objects in Primary S3 Bucket](./images/11-primary-bucket-objects.png) ![Replicated Objects in Secondary S3 Bucket](./images/12-secondary-bucket-objects.png)

---

## ✅ Key Takeaways

* **Seamless Hybrid Cloud Integration:** **AWS Storage Gateway (S3 File Gateway)** enables on-premises Linux/Windows servers to write files to Amazon S3 using standard **NFS/SMB** protocols without modifying existing applications.
* **Low-Latency Local Caching:** The `150 GiB` EBS cache disk provides fast local read/write performance while asynchronously uploading data to S3 in the background.
* **Automated Multi-Region Disaster Recovery:** Combining S3 File Gateway with **Cross-Region Replication (CRR)** ensures newly migrated on-premises data is immediately backed up across geographically separated AWS Regions (`us-east-1` $\rightarrow$ `us-west-2`).