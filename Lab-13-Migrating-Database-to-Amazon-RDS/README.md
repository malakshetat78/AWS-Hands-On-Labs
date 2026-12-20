# 🔄 Migrating a Database from Amazon EC2 to Amazon RDS

![Final Architecture](./images/00-final-architecture.png)

## 📖 Introduction & Scenario

In this challenge lab, I migrated a self-managed **MariaDB** database running locally on an **Amazon EC2** instance to a fully managed **Amazon Relational Database Service (Amazon RDS)** MariaDB instance.

By decoupling the database layer from the web server, the café eliminates manual database patching, simplifies automated backups, improves durability, and allows the application tier to scale independently. After migrating the existing order history using `mysqldump`, I updated **AWS Secrets Manager** so the PHP web application seamlessly switched to the new RDS instance, and stopped the local MariaDB service on EC2.

### 🎯 Objectives

* Provision a private **Amazon RDS MariaDB** (`10.6.25`) instance inside a VPC.
* Connect to the existing EC2 instance (`CafeServer`) via **AWS Systems Manager Session Manager** and export the `cafe_db` database using `mysqldump`.
* Configure VPC Security Groups (`dbSG`) to allow TCP port `3306` traffic from the EC2 application server to the RDS instance.
* Import the SQL dump into the RDS instance and verify data integrity.
* Update **AWS Secrets Manager** parameters (`/cafe/dbUrl`, `/cafe/dbUser`, `/cafe/dbPassword`), stop the local EC2 MariaDB service, and verify live order processing.

### 🏗️ Starting Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **Amazon RDS (MariaDB):** Fully managed relational database deployed in a private subnet.
* **Amazon EC2:** Hosts the Apache/PHP Café web application (and originally the local MariaDB database).
* **AWS Secrets Manager:** Stores database connection parameters dynamically retrieved by the PHP application.
* **AWS Systems Manager (Session Manager):** Provides secure browser-based terminal access to the EC2 instance.
* **Amazon VPC & Security Groups:** Controls network access (`dbSG`) on TCP port `3306`.

---

## 🚀 Step-by-Step Implementation

### Challenge 1: Creating the RDS Instance & Analyzing the Existing App (Tasks 1–2)

1. **Created the RDS MariaDB Instance:** Provisioned `CafeDatabase` using **MariaDB 10.6.25** (`db.t3.micro`, `20 GiB gp2`, `Dev/Test` template, `No` public access) inside `Lab VPC` (`lab-db-subnet-group`) with the `dbSG` security group attached.

![RDS Instance Available](./images/01-rds-available.png)

2. **Verified Existing Café Application:** Accessed `http://<public-ip>/cafe/` in the browser, placed test orders, and reviewed the **Order History** (showing 26 total orders stored in the local EC2 database).

![Café Web Application](./images/02-cafe-website.png) ![Order History Before Migration](./images/03-order-history-before.png)

3. **Connected via Session Manager:** Opened a browser-based shell to `CafeServer` using **AWS Systems Manager Session Manager** and switched to `ec2-user`.

![Session Manager Terminal](./images/04-session-manager.png)

---

### Challenge 2: Exporting Local Data & Establishing RDS Connectivity (Tasks 3–4)

1. **Inspected Local MariaDB & Retrieved Credentials:** Verified the local `mariadb` service status and retrieved `/cafe/dbPassword` from **AWS Secrets Manager**.

![Local MariaDB Status](./images/05-mariadb-status.png) ![Secrets Manager Password](./images/06-secrets-manager-password.png)

2. **Verified Local Database Contents:** Logged into the local MariaDB instance (`mysql -u root -p`) and inspected `cafe_db` tables (`order`, `order_item`, `product`, `product_group`), confirming 26 order records.

![Local MariaDB Login](./images/07-local-mariadb-login.png) ![Local Databases](./images/08-local-databases.png) ![Local Tables](./images/09-local-tables.png) ![Local Orders Table](./images/10-local-orders.png) ![Local Order Items Table](./images/11-local-order-items.png)

3. **Exported Database with `mysqldump`:** Exported the entire `cafe_db` database to `CafeDbDump.sql`:

   ```bash
   mysqldump --databases cafe_db -u root -p > CafeDbDump.sql
   ```

![Export Database Using mysqldump](./images/12-mysqldump-export.png)

4. **Configured RDS Security Group & Verified Connectivity:** Updated the **`dbSG`** inbound rules to allow **MYSQL/Aurora (TCP port `3306`)** from the EC2 security group, and verified connectivity using `nmap` (`3306/tcp open mysql`) and the MySQL CLI.

![dbSG Inbound Rule](./images/13-dbsg-inbound-rule.png) ![Nmap Port 3306 Open](./images/14-nmap-port-open.png) ![Connected to RDS MariaDB](./images/15-rds-mariadb-login.png)

---

### Challenge 3: Importing Data & Switching the Application to RDS (Tasks 5–6)

1. **Imported `CafeDbDump.sql` into Amazon RDS:** Restored the exported SQL dump directly into the RDS instance:

   ```bash
   mysql -u admin -p --host cafedatabase.cr3drkroodun.us-east-1.rds.amazonaws.com < CafeDbDump.sql
   ```

![Import Dump to RDS](./images/16-rds-import-dump.png)

2. **Verified Migrated Data on RDS:** Logged into the RDS instance and confirmed `cafe_db`, all 4 tables, and all 26 historical orders were successfully migrated.

![RDS Databases and Tables](./images/17-rds-databases-tables.png) ![RDS Orders Verified](./images/18-rds-orders-verified.png)

3. **Updated AWS Secrets Manager & Stopped Local MariaDB:** Updated `/cafe/dbUrl` to the RDS endpoint (`cafedatabase.cr3drkroodun.us-east-1.rds.amazonaws.com`) along with the RDS credentials, then stopped the local database on EC2 (`sudo service mariadb stop`).

![Update Secrets Manager Endpoint](./images/19-secrets-manager-update.png)

4. **Verified End-to-End Application on RDS:** Placed a new order (**Order Number: 27**) via the Café web application and checked **Order History**, confirming both the new order and all 26 migrated historical orders are now served directly from **Amazon RDS**.

![Order History After Migration](./images/20-order-history-after.png)

---

## ✅ Key Takeaways

* **Decoupled Architecture:** Moving the database off the EC2 instance onto **Amazon RDS** frees up EC2 compute/storage resources and enables managed backups, patching, and easier scaling.
* **Zero Code Changes:** Because the PHP application retrieves its database connection string from **AWS Secrets Manager**, migrating to RDS required only updating the secrets—no application code modifications.
* **Least-Privilege Networking:** Placing RDS in a private subnet and allowing port `3306` exclusively via Security Group referencing (`dbSG`) ensures the database is never exposed to the public internet.