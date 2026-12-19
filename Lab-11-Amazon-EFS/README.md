# 📂 Introducing Amazon Elastic File System (Amazon EFS)

![Amazon EFS Architecture](./images/00-architecture.png)

## 📖 Introduction

In this guided lab, I created and configured a scalable, fully managed **Amazon Elastic File System (Amazon EFS)** in a Virtual Private Cloud (VPC), mounted it to an **Amazon EC2** instance running Amazon Linux using the **NFSv4.1** protocol, and benchmarked its write performance using **Flexible IO (`fio`)** while monitoring real-time throughput metrics in **Amazon CloudWatch**.

### 🎯 Objectives

* Create a dedicated Security Group (`EFS Mount Target`) allowing inbound **NFS (TCP port 2049)** traffic from EFS clients.
* Provision a Regional **Amazon EFS** file system with mount targets across multiple Availability Zones.
* Connect to an Amazon Linux EC2 instance via **AWS Systems Manager Session Manager** and mount the EFS file system.
* Benchmark file system write performance using `fio` and analyze `PermittedThroughput` and `DataWriteIOBytes` in **Amazon CloudWatch**.

---

## 🛠️ AWS Services Used

* **Amazon EFS:** Managed, elastic NFS file storage shared across Availability Zones.
* **Amazon EC2:** Linux client instance where the EFS file system is mounted and benchmarked.
* **Amazon VPC & Security Groups:** Controls network access on TCP port `2049` between EC2 clients and EFS mount targets.
* **AWS Systems Manager (Session Manager):** Provides secure browser-based shell access to the EC2 instance.
* **Amazon CloudWatch:** Monitors EFS performance metrics (`PermittedThroughput` and `DataWriteIOBytes`).

---

## 🚀 Step-by-Step Implementation

### Task 1: Creating a Security Group for EFS Mount Targets

To allow EC2 instances with the `EFSClient` security group to communicate with the EFS file system:

1. Copied the Security Group ID of the existing `EFSClient` security group (`sg-0df96a1c3cda755d6`).
2. Created a new security group named **`EFS Mount Target`** in `Lab VPC` with an inbound rule allowing **NFS (TCP port `2049`)** from `sg-0df96a1c3cda755d6`.

![EFS Mount Target Security Group](./images/01-efs-security-group.png)

---

### Task 2: Creating an Amazon EFS File System

1. Navigated to the **Amazon EFS Console** and chose **Create file system** $\rightarrow$ **Customize**.
2. Configured the file system settings:
   * **Name:** `My First EFS File System`
   * **Automatic backups:** Disabled
   * **Lifecycle management:** Set to `None`
   * **VPC:** `Lab VPC`

![EFS General Settings](./images/02-efs-general-settings.png) ![EFS Review Step 1](./images/03-efs-review-step1.png)

3. Under **Network access**, detached the default security group from each Availability Zone mount target (`us-east-1a` and `us-east-1b`) and attached the **`EFS Mount Target`** security group.

![EFS Mount Targets](./images/04-efs-mount-targets.png)

---

### Tasks 3 & 4: Connecting to EC2 and Mounting the EFS File System

1. Connected to the Amazon Linux EC2 instance using **AWS Systems Manager Session Manager**.
2. Installed `amazon-efs-utils` and created a local mount directory:

   ```bash
   sudo su -l ec2-user
   sudo yum install -y amazon-efs-utils
   sudo mkdir efs
   ```
3. Retrieved the **NFSv4.1** mount command from the EFS Console (**Attach** button) and mounted the file system (`fs-0f080253bb698853c`):

![EFS Attach Instructions](./images/05-efs-attach-instructions.png)

4. Verified the mount using `sudo df -hT`, confirming the `nfs4` file system was mounted at `/home/ec2-user/efs` with `8.0E` (Exabytes) of elastic capacity.

![EFS Mounted Verification](./images/06-efs-mounted-df.png)

---

### Task 5: Benchmarking & Monitoring EFS Performance

#### 1. Write Performance Benchmark (`fio`)

Executed a 10 GiB synthetic write test using `fio` to measure IOPS and bandwidth:

```bash
sudo fio --name=fio-efs --filesize=10G --filename=./efs/fio-efs-test.img --bs=1M --nrfiles=1 --direct=1 --sync=0 --rw=write --iodepth=200 --ioengine=libaio
```

* **Result:** Achieved an average write bandwidth of **`121 MiB/s` (`127 MB/s`)** and **`121 IOPS`**, writing `10.0 GiB` in `84.6` seconds.

![FIO Benchmark Output](./images/07-fio-benchmark-output.png)

#### 2. Monitoring Metrics in Amazon CloudWatch

Navigated to **CloudWatch** $\rightarrow$ **All metrics** $\rightarrow$ **EFS** $\rightarrow$ **File System Metrics** to analyze the impact of the `fio` workload:

![CloudWatch EFS Metrics](./images/08-cloudwatch-efs-metrics.png)

* **`PermittedThroughput` (1h range):** Confirmed the file system's permitted throughput scaled up to **`5.369G` Bytes/Second** during the write test.

![CloudWatch PermittedThroughput](./images/09-cloudwatch-permitted-throughput.png)

* **`DataWriteIOBytes` (Sum, 1-minute period):** Observed a peak write volume of **`7.088G` Bytes** in a single 1-minute interval ($\approx 118\text{ MB/s}$ write throughput), matching the `fio` benchmark results.

![CloudWatch DataWriteIOBytes](./images/10-cloudwatch-data-write-io.png)

---

## ✅ Key Takeaways

* **Elastic Shared Storage:** Amazon EFS automatically grows and shrinks as files are added or removed, and can be mounted concurrently by multiple EC2 instances across Availability Zones.
* **Security Group Referencing:** Allowing NFS traffic (port `2049`) specifically from the `EFSClient` security group ID ensures only authorized instances can mount the file system.
* **Performance Visibility:** Combining `fio` benchmarking with **Amazon CloudWatch** metrics (`PermittedThroughput` and `DataWriteIOBytes`) provides clear insight into file system throughput and bursting behavior.