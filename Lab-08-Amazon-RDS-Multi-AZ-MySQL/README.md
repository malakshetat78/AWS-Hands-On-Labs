# Amazon RDS Multi-AZ MySQL Lab

## Introduction

This lab connects a web application to Amazon RDS for MySQL. The database runs in a Multi-AZ deployment, with a primary instance and a standby in separate Availability Zones. If the primary becomes unavailable, RDS can fail over to the standby.

![Starting architecture with a web server and two private subnets](screenshots/01-starting-architecture.png)

*Before the lab, the VPC already has a web server and two private subnets.*

![Target architecture with a primary MySQL instance and a standby](screenshots/02-completed-architecture.png)

*After setup, the web server connects to RDS, with the primary and standby in separate private subnets.*

## Lab walkthrough

### 1. Database security group

Allow MySQL traffic on TCP port **3306** from the web server's security group.

![MySQL inbound rule for the database security group](screenshots/03-database-security-group.png)

![Database security group created with its MySQL inbound rule](screenshots/security-group-created.png)

### 2. DB subnet group

Group two private subnets from different Availability Zones so RDS can place the primary and standby separately.

![DB subnet group spanning two Availability Zones](screenshots/04-private-db-subnet-group.png)

![DB subnet group creation confirmation](screenshots/db-subnet-group-created.png)

### 3. RDS database creation

Create an **RDS for MySQL** database using the **Multi-AZ DB instance** deployment. Attach the DB subnet group and database security group, and keep public access disabled.

![MySQL engine selected in the RDS creation form](screenshots/05-mysql-engine.png)

![Multi-AZ DB instance deployment selected in Amazon RDS](screenshots/06-multi-az-deployment.png)

![DB instance identifier and credentials configuration with the password masked by the console](screenshots/database-identity-settings.png)

![Database instance class and storage type](screenshots/database-instance-and-storage.png)

![Allocated storage and connectivity settings](screenshots/database-storage-and-connectivity.png)

![DB subnet group and public access settings](screenshots/07-private-connectivity.png)

![Existing database security group and port configuration](screenshots/08-database-security-group-selection.png)

![Database monitoring configuration](screenshots/database-monitoring.png)

![Initial database name and additional database options](screenshots/database-options.png)

### 4. Web application test

Open the web app's **RDS** tab and connect using the database endpoint and lab credentials. The **Address Book** displayed sample records after submission.

![Web application RDS connection form before submission](screenshots/09-web-app-rds-form.png)

![Address Book displaying sample records after connecting to MySQL](screenshots/10-address-book.png)

## Conclusion

The web application successfully read sample records from the private RDS for MySQL database. The Multi-AZ deployment provides a standby in a separate Availability Zone for failover.
