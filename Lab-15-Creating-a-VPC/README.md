# 🌐 Guided Lab: Creating an Amazon VPC

![Final VPC Architecture](./images/00-final-architecture.png)

## 📖 Introduction

In this guided lab, I manually built a custom **Amazon Virtual Private Cloud (Amazon VPC)** from scratch using the AWS Management Console. Rather than relying on the VPC wizard or the default VPC, I configured every networking component individually—including **Public and Private Subnets**, an **Internet Gateway (IGW)**, **Route Tables**, and a **Security Group**—and validated public internet connectivity by launching an **Amazon EC2** application server with User Data.

### 🎯 Objectives

* Deploy a custom VPC (`Lab VPC`) with a `/16` CIDR block and enable DNS hostnames.
* Create a **Public Subnet** (`10.0.0.0/24`) with auto-assign public IPv4 enabled and a **Private Subnet** (`10.0.2.0/23`).
* Create and attach an **Internet Gateway (`Lab IGW`)** to the VPC.
* Configure **Private** and **Public Route Tables** to direct internet-bound traffic (`0.0.0.0/0`) through the Internet Gateway.
* Create a Security Group (`App-SG`) allowing inbound HTTP traffic and launch an **App Server** EC2 instance in the Public Subnet to verify connectivity.

---

## 🛠️ AWS Services Used

* **Amazon VPC:** Custom VPC, Subnets, Internet Gateway, Route Tables, and Security Groups.
* **Amazon EC2:** Amazon Linux 2023 application server bootstrapped with Apache, PHP, and the Inventory web app via User Data.
* **AWS IAM:** Attached `Inventory-App-Role` to the EC2 instance.

---

## 🚀 Step-by-Step Implementation

### Task 1: Creating the VPC

1. Navigated to the **Amazon VPC Console** $\rightarrow$ **Your VPCs** $\rightarrow$ **Create VPC**.
2. Created **`Lab VPC`** with IPv4 CIDR block **`10.0.0.0/16`**.
3. Edited the VPC settings to check **Enable DNS hostnames** so EC2 instances automatically receive public DNS names.

![Lab VPC Created](./images/01-lab-vpc-created.png) ![VPC DNS Hostnames Enabled](./images/02-vpc-dns-settings.png)

---

### Task 2: Creating Public and Private Subnets

![Subnets Architecture](./images/00-subnets-architecture.png)

1. **Public Subnet:** Created **`Public Subnet`** (`10.0.0.0/24`) in the first Availability Zone (`us-east-1a`) and enabled **Auto-assign public IPv4 address** in its subnet settings.

![Public Subnet Created](./images/03-public-subnet.png) ![Auto-assign Public IPv4 Enabled](./images/04-public-subnet-auto-ip.png)

2. **Private Subnet:** Created **`Private Subnet`** (`10.0.2.0/23`) in the same Availability Zone (`us-east-1a`) for isolated backend resources.

![Private Subnet Created](./images/05-private-subnet.png)

---

### Task 3: Creating and Attaching an Internet Gateway

1. Created a new Internet Gateway named **`Lab IGW`**.
2. Attached **`Lab IGW`** (`igw-07de562759fce9b07`) to **`Lab VPC`**.

![Attach Internet Gateway to VPC](./images/06-igw-attach.png) ![Internet Gateway Attached](./images/07-igw-attached.png)

---

### Task 4: Configuring Route Tables

1. Renamed the default main route table of `Lab VPC` to **`Private Route Table`** (which routes `10.0.0.0/16` traffic locally).

![Private Route Table](./images/08-private-route-table.png)

2. Created a new **`Public Route Table`** in `Lab VPC`, added a default route (`0.0.0.0/0` $\rightarrow$ `Lab IGW`), and explicitly associated it with **`Public Subnet`**.

![Public Route Table Subnet Association](./images/09-public-rt-association-edit.png) ![Public Subnet Associated](./images/10-public-rt-associated.png)

---

### Task 5: Creating a Security Group for the Application Server

* Created a security group named **`App-SG`** in `Lab VPC` with an inbound rule allowing **HTTP (TCP port `80`)** from **Anywhere-IPv4 (`0.0.0.0/0`)**.

![App-SG Security Group](./images/11-app-sg.png)

---

### Task 6: Launching the Application Server in the Public Subnet

1. Launched an **Amazon Linux 2023** (`t2.micro`) EC2 instance named **`App Server`** inside **`Lab VPC`** $\rightarrow$ **`Public Subnet`**.
2. Attached **`App-SG`** and the **`Inventory-App-Role`** IAM instance profile, and passed the bash **User Data** script to install Apache (`httpd`), PHP, and the Inventory web application.
3. Waited until **`App Server`** reached **`Running`** state with **`2/2 checks passed`** and verified public web access via its Public IPv4 DNS.

![App Server Running](./images/12-app-server-running.png)

---

## ✅ Key Takeaways

* **What Makes a Subnet Public:** Simply naming a subnet "Public" or enabling auto-assign public IPv4 is not enough; a subnet is only truly public when its associated **Route Table** has a `0.0.0.0/0` route pointing to an attached **Internet Gateway**.
* **CIDR Sizing Best Practice:** Allocating a larger CIDR block (`/23`) to the Private Subnet than the Public Subnet (`/24`) reflects real-world architectures where most workloads (app servers, databases) reside privately.
* **Automated Bootstrapping:** Using EC2 **User Data** automates web server installation and application deployment immediately upon instance launch.