# 🏗️ Guided Lab: Automating Infrastructure Deployment with AWS CloudFormation

## 📖 Introduction

In this guided lab, I automated the deployment and lifecycle management of a layered AWS infrastructure using **Infrastructure as Code (IaC)** with **AWS CloudFormation**.

I deployed a base networking stack (`lab-network`) and an application stack (`lab-application`) that dynamically imports cross-stack exported values (`Fn::ImportValue`), performed an in-place stack update (`lab-application2.yaml`) to add an HTTPS security group rule without resource replacement, visually inspected both templates using **AWS Infrastructure Composer**, and validated stack deletion policies (`DeletionPolicy: Snapshot`) by confirming an automated **Amazon EBS** snapshot was preserved upon deleting the application stack.

### 🎯 Objectives

* Deploy a VPC networking layer (`lab-network`) using a YAML CloudFormation template and inspect exported outputs.
* Deploy an EC2 application layer (`lab-application`) referencing the networking stack via cross-stack imports.
* Update the running application stack (`lab-application2.yaml`) to allow inbound HTTPS (`port 443`) traffic without downtime.
* Explore and visualize CloudFormation templates using **AWS Infrastructure Composer**.
* Delete the application stack and verify that `DeletionPolicy: Snapshot` automatically preserved a backup snapshot of the `100 GiB` EBS data volume.

---

## 🛠️ AWS Services Used

* **AWS CloudFormation:** Stack creation, cross-stack output exports/imports (`Fn::ImportValue`), change sets, in-place updates, and `DeletionPolicy` lifecycle rules.
* **AWS Infrastructure Composer:** Visual drag-and-drop template editor and architecture visualizer.
* **Amazon VPC & Amazon EC2:** Provisioned via YAML templates (`lab-network.yaml`, `lab-application.yaml`).
* **Amazon EBS (Snapshots):** Automated snapshot creation (`Web Data`) triggered upon stack deletion.

---

## 🚀 Step-by-Step Implementation

### Task 1: Deploying the Networking Layer (`lab-network`)

1. Uploaded `lab-network.yaml` in the **AWS CloudFormation** console, named the stack **`lab-network`**, added tag `application = inventory`, and waited until the status reached **`CREATE_COMPLETE`**.

![lab-network Stack Created](./images/01-network-stack-complete.png)

2. Reviewed the **Outputs** tab, verifying the exported values (`lab-network-SubnetID` and `lab-network-VPCID`) made available for downstream stacks.

![lab-network Exported Outputs](./images/02-network-stack-outputs.png)

---

### Task 2: Deploying the Application Layer (`lab-application`)

1. Uploaded `lab-application.yaml` as **`lab-application`**, passing `NetworkStackName = lab-network` so the template imported the VPC ID and Public Subnet ID via `Fn::ImportValue`.

![lab-application Stack Created](./images/03-app-stack-complete.png)

2. Retrieved the generated EC2 Public DNS URL from the **Outputs** tab and opened it in a browser, confirming the sample CloudFormation web application launched successfully.

![CloudFormation Sample Web Application](./images/04-app-sample-website.png)

---

### Task 3: Updating the Application Stack (`lab-application2.yaml`)

1. Selected **`lab-application`** $\rightarrow$ **Update stack** $\rightarrow$ **Replace current template** and uploaded `lab-application2.yaml` (which adds an inbound rule for **HTTPS on TCP port `443`**).

![Update Stack with lab-application2.yaml](./images/05-update-stack-menu.png) ![Replace Current Template](./images/06-update-stack-template.png)

2. Submitted the update (`Replacement = False`), waited for **`UPDATE_COMPLETE`**, and verified in the EC2 **Security Groups** console that `WebServerSecurityGroup` now allowed both **HTTP (`80`)** and **HTTPS (`443`)**.

![Stack Update Complete](./images/07-stack-update-complete.png) ![Security Group Updated with Port 443](./images/08-sg-https-added.png)

---

### Task 4: Exploring Templates with AWS Infrastructure Composer

1. Opened **AWS Infrastructure Composer** from the CloudFormation console and loaded `lab-application2.yaml` to visually inspect the relationship between `WebServerInstance`, `DiskVolume`, `DiskMountPoint`, and `WebServerSecurityGroup`.

![Infrastructure Composer Application Template](./images/09-composer-app-template.png)

2. Loaded `lab-network.yaml` into Infrastructure Composer to visualize the VPC, Public Subnet, Internet Gateway, Route Table, and Network ACL associations.

![Infrastructure Composer Network Template](./images/10-composer-network-template.png)

---

### Task 5: Deleting the Stack & Verifying `DeletionPolicy: Snapshot`

1. Initiated deletion of the **`lab-application`** stack while leaving **`lab-network`** intact.

![Deleting lab-application Stack](./images/11-delete-app-stack.png)

2. Navigated to **Amazon EC2** $\rightarrow$ **Snapshots** and verified that CloudFormation automatically created and completed a `100 GiB` EBS snapshot named **`Web Data`** (`snap-06a46d181a71548f7`) prior to deleting the volume, as defined by `DeletionPolicy: Snapshot`.

![EBS Snapshot Preserved on Deletion](./images/12-ebs-snapshot-completed.png)

---

## ✅ Key Takeaways

* **Layered Infrastructure Architecture:** Separating networking (`lab-network`) and application (`lab-application`) stacks using `Outputs` and `Fn::ImportValue` enables modular reuse across environments and teams.
* **Controlled In-Place Updates:** CloudFormation evaluates change sets before applying updates, modifying existing resources (`Replacement = False`) without disrupting running instances.
* **Data Protection via DeletionPolicy:** Setting `DeletionPolicy: Snapshot` (or `Retain`) protects critical stateful resources like EBS volumes and RDS databases from accidental data loss during stack deletion.