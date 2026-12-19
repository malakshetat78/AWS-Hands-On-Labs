# ☁️ Creating an Amazon RDS Database & Connecting a Web Application

![Lab Architecture](./images/rds-guided-lab-arch.png)

## 📖 Introduction

In this project, I deployed a fully managed **MySQL** relational database using **Amazon Relational Database Service (Amazon RDS)** inside a Virtual Private Cloud (VPC) and connected it to a web application running on an **Amazon EC2** instance.

Traditionally, setting up and maintaining a database requires manual installation, patching, and backup management. By leveraging Amazon RDS, I simplified database provisioning while ensuring high security—placing the database in a private subnet and utilizing **AWS Secrets Manager** to securely store and retrieve database credentials without hard-coding them into the application.

### 🎯 Objectives

* Create and configure an Amazon RDS MySQL database instance within a private subnet.
* Configure VPC security groups to control network access to the database.
* Connect an EC2-hosted Inventory web application to the RDS database endpoint.
* Perform CRUD (Create, Read, Update, Delete) operations via the web application to verify database persistence.

---

## 🛠️ AWS Services Used

* **Amazon RDS (MySQL):** Managed relational database service.
* **Amazon VPC:** Network isolation using public and private subnets across two Availability Zones.
* **Amazon EC2:** Hosts the Inventory web application.
* **AWS Secrets Manager:** Securely stores the database connection credentials entered in the app.

---

## 🚀 Step-by-Step Implementation

### Task 1: Creating an Amazon RDS Database

In this task, I provisioned a MySQL database instance inside the `Lab VPC` with the following configurations:

1. **Engine Selection:** Navigated to the **RDS Console** and selected **Create database** using the **MySQL** engine.
2. **Template & Availability:** Selected the **Free tier** template (which automatically configures a Single-AZ DB instance).
3. **Settings & Credentials:**
   * **DB instance identifier:** `inventory-db`
   * **Master username:** `admin`
   * **Credentials management:** Self-managed (`lab-password`)
4. **Instance & Storage Configuration:**
   * **DB instance class:** Burstable classes (`db.t3.micro`)
   * **Storage type:** General Purpose SSD (`gp2`) with `20 GiB` allocated storage (Storage autoscaling disabled).
5. **Connectivity & Security:**
   * **VPC:** `Lab VPC`
   * **DB subnet group:** Default (spanning two private subnets across different Availability Zones).
   * **VPC security group:** Attached the existing `DB-SG` security group and removed the default one to restrict access strictly to the application tier.
6. **Additional Configuration:**
   * **Initial database name:** `inventory`
7. **Deployment:** Created the database and waited until the status changed to **Available**.

#### 📸 Result: RDS Instance Available

![RDS Database Available](./images/rds-db-available.png)

---

### Task 2: Configuring Web Application Communication with the Database

Once the database was up and running, I connected the pre-deployed Inventory web application (running on an EC2 instance) to the RDS instance:

1. **Accessed the Web App:** Opened the application in the browser using the EC2 instance's Public IP (`AppServerPublicIP`) and navigated to the **Settings** tab.
2. **Retrieved the Endpoint:** Returned to the RDS Console, opened `inventory-db`, and copied the **Endpoint** under the *Connectivity & Security* tab.
3. **Configured Connection:** Entered the following details into the application's settings page and clicked **Save**:
   * **Endpoint:** `inventory-db.ctd86t0dbikj.us-east-1.rds.amazonaws.com`
   * **Database:** `inventory`
   * **Username:** `admin`
   * **Password:** `lab-password`

> **Security Note:** Upon saving, the application securely stores these credentials in **AWS Secrets Manager** and retrieves them dynamically at runtime, eliminating the risk of hard-coded credentials.

#### 📸 Result: Web Application Settings Configuration

![App Settings Configuration](./images/app-settings.png)

---

### Task 3: Testing & Verifying Database Persistence (CRUD Operations)

After connecting the application to the `inventory` database, I tested data persistence by adding, updating, and deleting inventory records:

1. **Adding Records:** Inserted multiple new inventory items into the table (exceeding the minimum requirement of 5 records).

#### 📸 Result: Added Inventory Records

![Inventory Table Added](./images/inventory-added.png)

2. **Updating & Deleting Records:** Modified item quantities and deleted a test record to verify full read/write functionality. The application confirmed the changes with a **"Data Updated!"** message.

#### 📸 Result: Updated Inventory Records

![Inventory Table Updated](./images/inventory-updated.png)

---

## ✅ Key Takeaways

* **Managed Infrastructure:** Amazon RDS abstracts away administrative tasks like OS patching, database setup, and automated backups.
* **Network Security:** Placing the RDS instance in a private subnet and using dedicated Security Groups (`DB-SG`) ensures the database is not directly exposed to the public internet.
* **Decoupled Architecture:** Storing data in RDS rather than locally on the EC2 instance ensures data durability even if the application server fails, and allows multiple EC2 instances to share the same database.