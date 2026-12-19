# 🌐 Creating a Dynamic Website for the Café on Amazon EC2 (Multi-Region)

![Final Architecture](./images/00-final-architecture.png)

## 📖 Introduction & Scenario

Following the success of the café's static website, customers requested the ability to **place online orders** and view their order history. Because static hosting on Amazon S3 cannot process dynamic backend requests or database transactions, I deployed a dynamic **LAMP stack (Linux, Apache, MariaDB, PHP)** web application on **Amazon EC2**.

To support both development and production workflows—and establish **Disaster Recovery (DR)**—I first configured and tested the application in **US East (N. Virginia) `us-east-1`**, captured an **Amazon Machine Image (AMI)**, copied it to **US West (Oregon) `us-west-2`**, and launched a production instance integrated with **AWS Secrets Manager**.

### 🎯 Objectives

* Analyze an existing EC2 instance (`Lab IDE`) and configure its LAMP stack environment (Apache on port `8000`, MariaDB, PHP).
* Open inbound firewall rules via Security Groups to allow public web traffic.
* Deploy the dynamic Café PHP web application and configure database credentials securely using **AWS Secrets Manager**.
* Create a custom **AMI** (`CafeServer`) from the configured development instance and copy it to another AWS Region (`us-west-2`).
* Launch and verify a production EC2 instance (`ProdCafeServer`) in `us-west-2` with regional Secrets Manager parameters.

### 🏗️ Starting vs. Final Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **Amazon EC2:** Hosts the development (`Lab IDE`) and production (`ProdCafeServer`) LAMP stack web servers.
* **Amazon Machine Images (AMI):** Captures the configured server state and replicates it across AWS Regions.
* **AWS Secrets Manager:** Securely stores and dynamically provides database connection parameters and app settings in both `us-east-1` and `us-west-2`.
* **Amazon VPC & Security Groups:** Controls network access (`Lab IDE SG` and `cafeSG`) for ports `8000` (HTTP) and `22` (SSH).
* **AWS IAM:** Attached `CafeRole` to allow the EC2 instances to retrieve secrets from AWS Secrets Manager.

---

## 🚀 Step-by-Step Implementation

### Challenge 1: Preparing the EC2 Instance & LAMP Stack (Tasks 1–3)

1. **Analyzed the Existing Instance:** Inspected the running `Lab IDE` EC2 instance in `us-east-1` (public subnet, public IPv4 address, IAM role attached).
2. **Configured Apache & MariaDB:** Connected to the VS Code IDE on the instance, configured Apache (`httpd`) to listen on port `8000`, installed and started `mariadb105-server`, and created a symlink to `/var/www/html`.
3. **Opened Public Web Access:** Created a test `index.html` page and updated the `Lab IDE SG` inbound rules to allow **TCP port `8000`** from `0.0.0.0/0`.

![Lab IDE Security Group Inbound Rules](./images/01-sg-inbound-rules.png)

4. **Verified Web Server:** Loaded `http://<public-ip>:8000` in the browser and confirmed the test message displayed successfully.

![Test Web Page](./images/02-hello-web-server.png)

---

### Challenge 2: Installing & Testing the Dynamic Café Application (Tasks 4–5)

1. **Downloaded & Extracted Application Files:** Downloaded `setup.zip`, `db.zip`, `cafe.zip`, and the **AWS SDK for PHP**, extracting the web application into `/var/www/html/cafe/`.

![Extracting AWS SDK and App Files](./images/03-unzip-aws-sdk.png)

2. **Configured AWS Secrets Manager:** Ran `./set-app-parameters.sh` to store the 7 required application and database parameters securely in **AWS Secrets Manager** (`/cafe/dbPassword`, `/cafe/dbUser`, `/cafe/dbName`, `/cafe/dbUrl`, `/cafe/currency`, `/cafe/timeZone`, `/cafe/showServerInfo`).

![AWS Secrets Manager Parameters](./images/04-secrets-manager.png)

3. **Initialized & Verified MariaDB Database:** Ran `./set-root-password.sh` and `./create-db.sh`, then connected via the MySQL CLI using the password retrieved from Secrets Manager to verify the `cafe_db` schema and `product` table records.

![MariaDB Connection](./images/05-mariadb-login.png) ![MariaDB Databases and Tables](./images/06-mariadb-tables.png) ![MariaDB Product Table](./images/07-mariadb-products.png)

4. **Configured PHP Timezone & Tested Live Site:** Updated `/etc/php.ini` with `America/New_York`, restarted `httpd`, and verified that the dynamic Café website (`http://<public-ip>:8000/cafe/`) loaded properly with full Menu and Order History functionality.

![Live Dynamic Café Website](./images/08-cafe-dev-website.png)

---

### Challenge 3: Multi-Region Production Deployment via AMI (Tasks 6–7)

1. **Prepared Instance for Imaging:** Set a static hostname (`cafeserver`) and generated an SSH RSA key pair (`~/.ssh/id_rsa`) added to `authorized_keys`.

![Hostname and SSH Key Generation](./images/09-hostname-ssh-keygen.png)

2. **Created Custom AMI (`CafeServer`):** Captured an AMI from the configured `Lab IDE` instance in `us-east-1`.

![Create AMI Configuration](./images/10-create-ami.png) ![AMI Creation Initiated](./images/11-ami-creating.png)

3. **Copied AMI to Oregon (`us-west-2`):** Once `CafeServer` became **Available**, copied the AMI to the **US West (Oregon) `us-west-2`** region for production deployment and disaster recovery.

![Copy AMI to Oregon](./images/12-copy-ami-oregon.png)

4. **Launched Production Instance (`ProdCafeServer`):** Launched a `t2.small` EC2 instance from the copied AMI in `us-west-2` inside `Lab VPC Region 2` (Public Subnet), attached the `CafeRole` IAM instance profile, and created a new Security Group (`cafeSG`) allowing **SSH (port `22`)** and **Custom TCP (port `8000`)** from `0.0.0.0/0`.

![Launch Prod Instance Network Settings](./images/13-prod-network-sg.png) ![Prod Security Group Rules](./images/14-prod-sg-rules.png)

5. **Configured Regional Secrets Manager Parameters:** Updated `set-app-parameters.sh` with `region="us-west-2"` and the new `ProdCafeServer` Public DNS, then executed the script to create the 7 secrets in the Oregon region.

![Update Script for Oregon Region](./images/15-update-params-script.png) ![Run Script for Oregon Secrets](./images/16-run-params-script.png)

6. **Verified Production Website & Placed Order:** Accessed `http://<prod-public-ip>:8000/cafe/`, navigated to the Menu, and successfully placed an online order—confirming end-to-end database and Secrets Manager integration in `us-west-2`.

![Production Order Confirmation](./images/17-prod-order-confirmation.png)

---

## ✅ Key Takeaways

* **Dynamic vs. Static Hosting:** Amazon EC2 with a LAMP stack enables server-side processing (PHP) and relational database transactions (MariaDB) required for e-commerce and online ordering.
* **Secure Configuration Management:** Using **AWS Secrets Manager** decouples sensitive credentials from application code and simplifies multi-region deployments.
* **Multi-Region Portability & DR:** Capturing a golden **AMI** and copying it across AWS Regions allows rapid, consistent provisioning of separate Development (`us-east-1`) and Production (`us-west-2`) environments.