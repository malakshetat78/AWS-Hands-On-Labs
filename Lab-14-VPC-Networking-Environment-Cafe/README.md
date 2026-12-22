# 🛡️ Creating a VPC Networking Environment for the Café

![Final VPC Architecture](./images/00-final-architecture.png)

## 📖 Introduction & Scenario

In this challenge lab, I designed and built a secure, multi-layered **Amazon Virtual Private Cloud (Amazon VPC)** networking environment for the café's nonproduction testing tier.

To protect the application server from direct internet exposure, I placed it inside a **Private Subnet** and implemented a **Bastion Host (Jump Box)** in a **Public Subnet** for secure administrative SSH access using **SSH Agent Forwarding (Passthrough)**. I also deployed a **NAT Gateway** to allow outbound internet access (for OS patching/updates) from the private subnet, and added a **Custom Network ACL (NACL)** to enforce stateless subnet-level traffic filtering.

### 🎯 Objectives

* Create **Public** (`10.0.0.0/24`) and **Private** (`10.0.1.0/24`) subnets within `Lab VPC` (`10.0.0.0/16`).
* Attach an **Internet Gateway (IGW)** and configure public routing for internet-facing resources.
* Deploy a **Bastion Host** in the Public Subnet and a **Private Instance** in the Private Subnet using separate SSH key pairs (`vockey` and `vockey2`).
* Deploy a **NAT Gateway** with an Elastic IP and configure a **Private Route Table** for outbound internet access.
* Implement defense-in-depth by creating a **Custom Network ACL** (`Lab Network ACL`) to explicitly deny ICMP traffic at the subnet boundary.

---

## 🛠️ AWS Services Used

* **Amazon VPC:** Subnets, Internet Gateway, NAT Gateway, Route Tables, and Network ACLs.
* **Amazon EC2:** Bastion Host, Private Instance, and Test Instance (Amazon Linux 2023).
* **Security Groups:** Stateful instance-level firewalls (`Bastion Host SG`, `Private Instance SG`, `Test SG`).
* **Network ACLs:** Stateless subnet-level firewall (`Lab Network ACL`).

---

## 🚀 Step-by-Step Implementation

### Challenge 1: Building the VPC Network, Bastion Host & NAT Gateway (Tasks 1–8)

#### 1. Public Subnet, Internet Gateway & Public Routing

* Created **`Public Subnet`** (`10.0.0.0/24`) in `us-east-1a` inside `Lab VPC`.
* Created **`Lab Internet Gateway`** and attached it to `Lab VPC`.
* Updated the public route table with a default route (`0.0.0.0/0` $\rightarrow$ `Lab Internet Gateway`) and associated it with `Public Subnet`.

![Public Subnet Created](./images/01-public-subnet.png) ![Internet Gateway Attached](./images/02-internet-gateway.png) ![Public Route Configuration](./images/03-public-route.png) ![Public Subnet Association](./images/04-public-subnet-association.png)

#### 2. Launching & Connecting to the Bastion Host

* Launched **`Bastion Host`** (`t2.micro`, Amazon Linux 2023) in `Public Subnet` with auto-assign public IP enabled and a Security Group (`Bastion Host SG`) restricting SSH (port `22`) to my IP only.
* Verified SSH connectivity from the local terminal using `labsuser.pem`.

![Bastion Host Running](./images/05-bastion-host-running.png) ![SSH Connection to Bastion Host](./images/06-bastion-ssh.png)

#### 3. Private Subnet, NAT Gateway & Private Routing

* Created **`Private Subnet`** (`10.0.1.0/24`) in `us-east-1a`.
* Provisioned **`Lab NAT Gateway`** in `Public Subnet` with an allocated Elastic IP and waited for its state to become **Available**.
* Created **`Private Route Table`**, added a route (`0.0.0.0/0` $\rightarrow$ `Lab NAT Gateway`), and associated it with `Private Subnet`.

![Private Subnet Created](./images/07-private-subnet.png) ![NAT Gateway Available](./images/08-nat-gateway-available.png) ![Private Route Table Routes](./images/09-private-route-table.png) ![Private Route Table Subnet Association](./images/10-private-route-association.png)

#### 4. Launching the Private Instance & Testing SSH Passthrough

![Bastion to Private Architecture](./images/00-bastion-to-private-arch.png)

* Created a separate SSH key pair named **`vockey2`** to maintain credential isolation between the Bastion Host and the Private Instance.
* Launched **`Private Instance`** (`t2.micro`) inside `Private Subnet` (no Public IP) with **`Private Instance SG`** allowing SSH (port `22`) **exclusively** from `Bastion Host SG`.
* Configured SSH agent forwarding (`ssh-add` / `ssh -A`) to hop securely from the Bastion Host to the Private Instance without storing private keys on the Bastion Host.

![Key Pair vockey2](./images/11-key-pair-vockey2.png) ![Private Instance Summary](./images/12-private-instance.png)

---

### Challenge 2: Enhancing Security with a Custom Network ACL (Tasks 9–10)

![Private to Test NACL Architecture](./images/00-private-to-test-arch.png)

To add a stateless network security layer on top of Security Groups:

1. Created a custom Network ACL named **`Lab Network ACL`** in `Lab VPC`.
2. Configured Rule **`100`** on both Inbound and Outbound rules to allow all traffic (`0.0.0.0/0`), then associated `Lab Network ACL` with **`Private Subnet`**.

![NACL Inbound Rules](./images/13-nacl-inbound.png) ![NACL Outbound Allow Rules](./images/14-nacl-outbound-allow.png) ![NACL Associated with Private Subnet](./images/15-nacl-subnet-association.png)

3. Added an explicit **Outbound Deny rule (Rule `90`)** for **Custom ICMP – IPv4** evaluated *before* Rule `100`, immediately blocking ICMP ping traffic from the Private Subnet to the target IP while leaving other traffic unaffected.

![NACL Outbound Deny ICMP Rule](./images/16-nacl-deny-icmp.png)

---

## ✅ Key Takeaways

* **Defense in Depth:** Combining **Security Groups** (stateful, instance-level) with **Network ACLs** (stateless, subnet-level with explicit Deny rules) provides layered network protection.
* **Zero Public Exposure for App Tier:** Keeping application servers in a **Private Subnet** behind a **Bastion Host** and **NAT Gateway** prevents direct inbound internet access while still allowing outbound OS updates.
* **Credential Hygiene:** Using separate key pairs (`vockey` & `vockey2`) with **SSH Agent Forwarding** eliminates the risk of storing private keys on an internet-facing Bastion Host.