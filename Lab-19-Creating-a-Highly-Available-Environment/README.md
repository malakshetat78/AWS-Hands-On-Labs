# ⚖️ Guided Lab: Creating a Highly Available Environment on AWS

![Final High Availability Architecture](./images/00-final-architecture.png)

## 📖 Introduction

In this guided lab, I transformed a single-instance web application into a fault-tolerant, **Highly Available (HA)** three-tier architecture deployed across multiple Availability Zones (`us-east-1a` and `us-east-1b`).

I provisioned an internet-facing **Application Load Balancer (`Inventory-LB`)** across two public subnets, created a custom **Amazon Machine Image (`Web Server AMI`)**, and configured an **Amazon EC2 Auto Scaling Group (`Inventory-ASG`)** to maintain healthy application servers across two private subnets. I also implemented strict three-tier **Security Group** chaining, tested automated failover by terminating a running EC2 instance, and enhanced infrastructure resilience by configuring **Multi-AZ** for **Amazon RDS** and deploying a second **NAT Gateway** in Availability Zone 2.

### 🎯 Objectives

* Inspect the pre-provisioned Multi-AZ **Amazon VPC** (`Lab VPC`) networking components.
* Create an internet-facing **Application Load Balancer (`Inventory-LB`)** and **Target Group (`Inventory-App`)** spanning two public subnets.
* Create a custom **AMI** (`Web Server AMI`), **Launch Template (`Inventory-LT`)**, and **Auto Scaling Group (`Inventory-ASG`)** across two private subnets.
* Enforce three-tier network security using Security Group referencing (`Inventory-LB` $\rightarrow$ `Inventory-App` $\rightarrow$ `Inventory-DB`).
* Validate load balancing across Availability Zones and test self-healing failover by terminating an EC2 instance.
* *(Optional Tasks)* Convert `inventory-db` to a **Multi-AZ** deployment (`db.t3.small`) and deploy a second **NAT Gateway (`NatGateway2`)** with `Private Route Table 2` for AZ-level redundancy.

### 🏗️ Starting Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **Elastic Load Balancing (ALB):** Distributes incoming HTTP/HTTPS traffic across healthy targets in multiple Availability Zones.
* **Amazon EC2 Auto Scaling:** Automatically maintains desired capacity (`2` instances) across `Private Subnet 1` and `Private Subnet 2` and replaces unhealthy or terminated instances.
* **Amazon VPC:** Multi-AZ Public & Private Subnets, Internet Gateway, Dual NAT Gateways, and Route Tables.
* **Security Groups:** Implements layered three-tier firewall rules (`Inventory-LB`, `Inventory-App`, `Inventory-DB`).
* **Amazon RDS (MySQL):** Scaled to `db.t3.small` with **Multi-AZ** standby instance for database high availability.

---

## 🚀 Step-by-Step Implementation

### Tasks 1 & 2: Inspecting VPC & Creating the Application Load Balancer

![ALB Architecture](./images/00-alb-architecture.png)

1. Inspected **`Lab VPC`** (`10.0.0.0/16`), verifying its public/private subnets across two Availability Zones, `Lab IG` Internet Gateway, and route tables.
2. Created the **`Inventory-LB`** Security Group allowing inbound **HTTP (`80`)** and **HTTPS (`443`)** traffic from `0.0.0.0/0`.

![Inventory-LB Security Group Rules](./images/01-alb-sg-rules.png) ![Inventory-LB Security Group Created](./images/02-alb-sg-created.png)

3. Created the **`Inventory-App`** Target Group (`Instances`, `HTTP:80`) with accelerated health checks (**Healthy threshold:** `2`, **Interval:** `10s`).

![Target Group Health Check Settings](./images/03-tg-health-checks.png) ![Target Group Created](./images/04-tg-created.png)

4. Provisioned the internet-facing **`Inventory-LB`** Application Load Balancer mapped to `Public Subnet 1` (`us-east-1a`) and `Public Subnet 2` (`us-east-1b`), forwarding traffic to `Inventory-App`.

![Application Load Balancer Active](./images/05-alb-active.png)

---

### Task 3: Creating an AMI, Launch Template & Auto Scaling Group

![Auto Scaling Architecture](./images/00-asg-architecture.png)

1. Created **`Web Server AMI`** from the running `Web Server 1` EC2 instance.

![Creating Web Server AMI](./images/06-creating-ami.png)

2. Created Launch Template **`Inventory-LT`** using `Web Server AMI`, `t2.micro`, `vockey` key pair, `Inventory-App` security group, `Inventory-App-Role` IAM profile, and User Data to deploy the Inventory web app.
3. Created Auto Scaling Group **`Inventory-ASG`** (`Desired: 2`, `Min: 2`, `Max: 2`) spanning **`Private Subnet 1`** and **`Private Subnet 2`**, attached to the `Inventory-App` target group with ELB health checks enabled.

![Auto Scaling Group at Desired Capacity](./images/07-asg-healthy.png)

---

### Task 4: Enforcing Three-Tier Security Group Chaining

Configured strict tier-to-tier firewall rules so each layer accepts traffic only from the tier directly above it:

1. **`Inventory-App` SG:** Updated inbound rules to allow **HTTP (`80`)** exclusively from **`Inventory-LB`** (`sg-0ff92bae8cf6fcd99`).

![Inventory-App Security Group](./images/08-app-sg-updated.png)

2. **`Inventory-DB` SG:** Replaced the VPC-wide rule with a least-privilege inbound rule allowing **MYSQL/Aurora (`3306`)** exclusively from **`Inventory-App`** (`sg-0cc46521dcbe4b6e5`).

![Inventory-DB Security Group](./images/09-db-sg-updated.png)

---

### Tasks 5 & 6: Testing Load Balancing & High Availability Failover

![Traffic Flow Diagram](./images/00-traffic-flow.png)

1. **Verified Multi-AZ Load Balancing:** Confirmed both private instances registered as **`Healthy`** in `Inventory-App`, then accessed the ALB DNS name in a browser and observed requests alternating between **`us-east-1a`** (`i-0bee181af8718c535`) and **`us-east-1b`** (`i-04cd183696a88c379`).

![Target Group Healthy Targets](./images/10-tg-targets-healthy.png) ![ALB Routing to AZ us-east-1a](./images/11-alb-test-az1.png) ![ALB Routing to AZ us-east-1b](./images/12-alb-test-az2.png)

2. **Simulated Instance Failure:** Terminated instance `i-0bee181af8718c535` in `us-east-1a`. The ALB immediately routed all user requests seamlessly to the surviving instance in `us-east-1b` with zero downtime.

![Instance Terminated](./images/13-instance-terminated.png) ![Zero Downtime Failover to us-east-1b](./images/14-failover-az2.png)

3. **Verified Auto Scaling Self-Healing:** Within minutes, `Inventory-ASG` detected the terminated instance and automatically launched a replacement instance (`i-0463d07ef0fe00ce8`) in `us-east-1a`, restoring full Multi-AZ capacity (`2/2 checks passed`).

![Replacement Instance Launched](./images/15-asg-replacement-launching.png) ![Replacement Instance Healthy](./images/16-asg-replacement-healthy.png)

---

### Optional Tasks 1 & 2: Multi-AZ Database & Redundant NAT Gateway

1. **Multi-AZ Amazon RDS:** Modified `inventory-db` to enable **Multi-AZ deployment** (standby instance in a secondary AZ) and scaled the instance class to **`db.t3.small`** with immediate application.

![RDS Multi-AZ Standby Enabled](./images/17-rds-multi-az-config.png) ![RDS Modifying to Multi-AZ](./images/18-rds-modifying.png)

2. **Highly Available NAT Gateway (`NatGateway2`):** Provisioned a second NAT Gateway (**`NatGateway2`**) in **`Public Subnet 2`** (`us-east-1b`), created **`Private Route Table 2`** routing `0.0.0.0/0` to `NatGateway2`, and associated it with **`Private Subnet 2`** to eliminate single-AZ NAT dependencies.

![NatGateway2 Created](./images/19-nat-gateway-2.png) ![Private Route Table 2 Routes](./images/20-private-rt-2-routes.png) ![Private Subnet 2 Associated](./images/21-private-rt-2-association.png)

---

## ✅ Key Takeaways

* **Eliminating Single Points of Failure:** Combining an **Application Load Balancer**, **Multi-AZ Auto Scaling**, **Multi-AZ RDS**, and **per-AZ NAT Gateways** ensures the application survives both instance-level and Availability Zone-level failures.
* **Self-Healing Infrastructure:** EC2 Auto Scaling continuously monitors instance health and automatically replaces terminated or unhealthy nodes without manual intervention.
* **Defense in Depth:** Placing application servers and databases in private subnets with chained Security Groups (`ALB` $\rightarrow$ `App` $\rightarrow$ `DB`) isolates backend tiers from direct internet access.