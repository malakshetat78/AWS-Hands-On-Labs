# 🔗 Guided Lab: Creating a VPC Peering Connection & Analyzing VPC Flow Logs

![Final VPC Peering Architecture](./images/00-final-architecture.png)

## 📖 Introduction

In this guided lab, I established a private **Amazon VPC Peering Connection** between two isolated Virtual Private Clouds—**`Lab VPC`** (`10.0.0.0/16`) hosting an Inventory web application on EC2, and **`Shared VPC`** (`10.5.0.0/16`) hosting a private MySQL RDS database with no Internet Gateway.

After configuring bidirectional routing across both VPCs, I enabled **VPC Flow Logs** on `Shared VPC`, tested database connectivity from the web application across the peering connection, and analyzed the captured network traffic on port `3306` in **Amazon CloudWatch Logs**.

### 🎯 Objectives

* Create and accept a **VPC Peering Connection (`Lab-Peer`)** between `Lab VPC` and `Shared VPC`.
* Update **Route Tables** in both VPCs to enable private, bidirectional traffic routing.
* Enable **VPC Flow Logs** on `Shared VPC` and stream logs to **Amazon CloudWatch Logs**.
* Verify private cross-VPC connectivity by connecting the Inventory EC2 application to the RDS MySQL instance.
* Analyze **VPC Flow Logs** to inspect accepted TCP traffic on port `3306`.

### 🏗️ Starting Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **Amazon VPC:** VPC Peering Connections, Route Tables, and VPC Flow Logs.
* **Amazon EC2:** Hosts the Inventory web application inside `Lab VPC` (Public Subnet).
* **Amazon RDS (MySQL):** Private database instance inside `Shared VPC` (Private Subnet, no IGW).
* **Amazon CloudWatch Logs:** Captures and displays VPC Flow Log events (`ShareVPCFlowLogs`).
* **AWS IAM:** Utilized `vpc-flow-logs-Role` to publish flow logs to CloudWatch.

---

## 🚀 Step-by-Step Implementation

### Task 1: Creating & Accepting the VPC Peering Connection

1. Navigated to **VPC Console** $\rightarrow$ **Peering connections** $\rightarrow$ **Create peering connection**.
2. Configured **`Lab-Peer`** with **`Lab VPC`** (`10.0.0.0/16`) as the Requester and **`Shared VPC`** (`10.5.0.0/16`) as the Accepter.
3. Selected **Actions** $\rightarrow$ **Accept request**, transitioning `Lab-Peer` (`pcx-02e5ea104a5a7ef4d`) to **`Active`**.

![Create Peering Connection](./images/01-create-peering.png) ![Peering Connection Active](./images/02-peering-active.png)

---

### Task 2: Configuring Bidirectional Route Tables

![Peering Route Tables Diagram](./images/00-route-tables-diagram.png)

To allow traffic to flow privately between both VPCs:

1. **`Lab Public Route Table` (`Lab VPC`):** Added a route for destination **`10.5.0.0/16`** targeting **`Lab-Peer`** (`pcx-02e5ea104a5a7ef4d`).

![Lab VPC Route Table](./images/03-lab-vpc-route.png)

2. **`Shared-VPC Route Table` (`Shared VPC`):** Added the reverse route for destination **`10.0.0.0/16`** targeting **`Lab-Peer`** (`pcx-02e5ea104a5a7ef4d`).

![Shared VPC Route Table](./images/04-shared-vpc-route.png)

---

### Task 3: Enabling VPC Flow Logs

* Selected **`Shared VPC`** $\rightarrow$ **Flow logs** $\rightarrow$ **Create flow log** (`SharedVPCLogs`) with a **1-minute** aggregation interval, streaming to a new CloudWatch log group named **`ShareVPCFlowLogs`** using `vpc-flow-logs-Role`.

![CloudWatch Log Group Created](./images/05-flow-logs-group.png)

---

### Task 4: Testing the VPC Peering Connection

1. Accessed the Inventory web application via the EC2 Public IP (`184.198.180.0`) and opened **Settings**.

![Inventory App Initial Page](./images/06-inventory-initial.png)

2. Configured the database connection using the private RDS endpoint (`inventory-db.ctda9nn4dmbh.us-east-1.rds.amazonaws.com`), database `inventory`, username `admin`, and password `lab-password`.

![Inventory App Settings](./images/07-inventory-settings.png)

3. Clicked **Save** and confirmed the inventory records loaded successfully—proving private connectivity across the peering connection (since `Shared VPC` has no Internet Gateway).

![Inventory Data Loaded](./images/08-inventory-loaded.png)

---

### Task 5: Analyzing VPC Flow Logs in CloudWatch

Opened the `ShareVPCFlowLogs` log group and inspected the `eni-08e9e92a2b6ad39fe` log stream, verifying accepted bidirectional MySQL traffic on **port `3306`**:

* **App Server (`10.0.0.44`) $\rightarrow$ RDS (`10.5.2.64`):** Destination port `3306`, protocol `6` (TCP), action **`ACCEPT OK`**.
* **RDS (`10.5.2.64`) $\rightarrow$ App Server (`10.0.0.44`):** Source port `3306`, action **`ACCEPT OK`**.

![VPC Flow Logs Events](./images/09-flow-logs-events.png)

---

## ✅ Key Takeaways

* **Private Cross-VPC Connectivity:** VPC Peering routes traffic privately over the AWS backbone without traversing the public internet or requiring an Internet Gateway on the database VPC.
* **Bidirectional Routing Required:** Both the Requester and Accepter VPC route tables must have explicit routes pointing to the peering connection (`pcx-id`) for traffic to succeed.
* **Network Observability:** **VPC Flow Logs** provide packet-level metadata (`srcaddr`, `dstaddr`, `dstport`, `ACCEPT/REJECT`) essential for auditing and troubleshooting cross-VPC communication.