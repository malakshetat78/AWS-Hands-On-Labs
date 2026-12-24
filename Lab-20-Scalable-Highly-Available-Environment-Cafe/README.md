# 📈 Challenge Lab: Creating a Scalable and Highly Available Environment for the Café

![Final Architecture](./images/00-final-architecture.png)

## 📖 Introduction & Scenario

In this challenge lab, I transformed the café's single-instance web application deployment into a resilient, **Multi-AZ, Highly Available, and Auto-Scaling** architecture on AWS to handle sudden traffic spikes (such as the café being featured on a popular TV food show).

I extended the private network across two Availability Zones by provisioning a second **NAT Gateway** and configuring its route table, created a **Launch Template** from the café's golden AMI (`Cafe WebServer Image`), configured an **Auto Scaling Group (`Cafe-ASG`)** with a **Target Tracking Scaling Policy** based on CPU utilization, and deployed an internet-facing **Application Load Balancer (`Cafe-ALB`)** across public subnets to distribute customer requests across healthy backend instances.

### 🎯 Objectives

* Inspect the existing VPC network topology (`Lab VPC`), security groups (`CafeSG`), and pre-built AMI (`Cafe WebServer Image`).
* Extend Multi-AZ outbound internet access by deploying a second **NAT Gateway** and updating the route table for **`Private Subnet 2`**.
* Create a **Launch Template** (`Cafe-Launch-Template`) using `Cafe WebServer Image` (`t2.micro`, `CafeSG`, `CafeRole`).
* Configure an **Auto Scaling Group (`Cafe-ASG`)** across `Private Subnet 1` and `Private Subnet 2` (`Min: 2`, `Desired: 2`, `Max: 6`) with a **Target Tracking Scaling Policy** (`Average CPU utilization` at `25%`).
* Deploy an internet-facing **Application Load Balancer (`Cafe-ALB`)** and **Target Group (`Cafe-TG`)**, attach them to `Cafe-ASG`, and verify live application delivery and auto-scaling behavior.

### 🏗️ Starting Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **Elastic Load Balancing (ALB):** Internet-facing `Cafe-ALB` distributing HTTP traffic across public subnets in two Availability Zones.
* **Amazon EC2 Auto Scaling:** `Cafe-ASG` automatically maintaining and scaling application instances (`2` to `6`) across private subnets based on CPU load.
* **Amazon VPC:** Multi-AZ Public & Private Subnets, Dual NAT Gateways, and custom Route Tables.
* **Security Groups:** Layered firewall rules (`CafeALBSG` for public HTTP access and `CafeSG` allowing HTTP traffic from the load balancer).
* **AWS Systems Manager (Session Manager):** Secure shell access to private EC2 instances for CPU load testing (`stress`).

---

## 🚀 Step-by-Step Implementation

### Tasks 1 & 2: Inspecting the Environment & Configuring Multi-AZ NAT Routing

1. Inspected `Lab VPC` (`10.0.0.0/16`), security group `CafeSG`, and confirmed the golden AMI **`Cafe WebServer Image`** was available.
2. Deployed a second **NAT Gateway** in `Public Subnet 2` (Availability Zone B) and updated the route table associated with **`Private Subnet 2`** (`0.0.0.0/0` $\rightarrow$ `nat-0aaa0c29cceea2835`) so private instances in both AZs have redundant outbound internet access.

![Private Subnet 2 Route Table Updated](./images/01-private-subnet-2-routes.png)

---

### Task 3: Creating the Key Pair & Launch Template

1. Created a new RSA key pair named **`Cafe-Key`**.

![Key Pair Cafe-Key Created](./images/02-create-key-pair.png)

2. Created Launch Template **`Cafe-Launch-Template`** (`lt-07cc7dcde128aa6d7`) configured with:
   * **AMI:** `Cafe WebServer Image`
   * **Instance Type:** `t2.micro`
   * **Key Pair:** `Cafe-Key`
   * **Security Group:** `CafeSG`
   * **Resource Tag:** `Name = webserver`
   * **IAM Instance Profile:** `CafeRole`

![Launch Template Created](./images/03-launch-template.png)

---

### Task 4: Creating the Auto Scaling Group with Target Tracking

1. Created Auto Scaling Group **`Cafe-ASG`** using `Cafe-Launch-Template` across **`Private Subnet 1`** and **`Private Subnet 2`**.
2. Configured capacity limits (**Desired:** `2`, **Min:** `2`, **Max:** `6`) and attached a **Target Tracking Scaling Policy** targeting **Average CPU utilization = `25%`** with a `60`-second warmup period.

![Auto Scaling Group Cafe-ASG Created](./images/04-asg-created.png)

---

### Task 5: Creating the Application Load Balancer & Integrating with ASG

1. Created Security Group **`CafeALBSG`** (`sg-0227e3913eb46e684`) allowing inbound **HTTP (`80`)** traffic from anywhere (`0.0.0.0/0`).

![CafeALBSG Security Group](./images/05-alb-security-group.png)

2. Created Target Group **`Cafe-TG`** (`HTTP:80`) and provisioned the internet-facing Application Load Balancer **`Cafe-ALB`** across both public subnets (`us-east-1a` and `us-east-1b`), waiting until its status became **`Active`**.

![Cafe-ALB Active](./images/06-alb-active.png)

3. Attached **`Cafe-TG`** to **`Cafe-ASG`** under the *Integrations* tab, updated **`CafeSG`** inbound rules to permit HTTP traffic from the load balancer, and confirmed both backend targets registered as **`Healthy`** in `Cafe-TG`.

![Cafe-ASG Integrated with Cafe-TG](./images/07-asg-tg-integration.png) ![CafeSG Inbound Rules Updated](./images/08-cafesg-updated.png) ![Cafe-TG Healthy Targets](./images/09-tg-healthy-targets.png)

---

### Task 6: Testing Load Balancing & Auto Scaling Under Load

1. Accessed `http://Cafe-ALB-208799116.us-east-1.elb.amazonaws.com/cafe` in a web browser and verified the Café web application loaded seamlessly across the Multi-AZ backend instances.

![Café Web Application via ALB](./images/10-cafe-web-app-alb.png)

2. Connected to a running `webserver` instance via **AWS Systems Manager Session Manager** and ran a CPU stress test (`stress --cpu 1 --timeout 600`) to trigger the `25%` CPU target tracking alarm and verify automatic scale-out.

---

## ✅ Key Takeaways

* **Multi-AZ Resilience:** Deploying NAT Gateways, private application subnets, and ALB listeners across at least two Availability Zones protects the application against single-AZ outages.
* **Elasticity via Target Tracking:** Configuring an **Auto Scaling Target Tracking Policy** (`Average CPU = 25%`) automatically provisions additional EC2 capacity during traffic spikes and scales back in when demand subsides.
* **Zero Direct Internet Exposure:** Application servers reside exclusively in private subnets and receive HTTP requests strictly through **`Cafe-ALB`**.