# ⚡ Guided Lab: Implementing a Serverless Architecture on AWS

![Serverless Architecture Workflow](./images/00-architecture.png)

## 📖 Introduction & Scenario

In this guided lab, I built an event-driven, **Serverless Inventory-Tracking System** on AWS using **AWS Lambda**, **Amazon S3**, **Amazon DynamoDB**, **Amazon SNS**, and **Amazon Cognito**—completely eliminating the need to provision or manage EC2 servers.

When store locations upload CSV inventory files to an **Amazon S3** bucket, an S3 Event Notification automatically triggers the **`Load-Inventory`** Lambda function (`Python 3.8`) to parse the CSV rows and insert them into an **Amazon DynamoDB** table (`Inventory`). A **DynamoDB Stream** then triggers a second Lambda function (**`Check-Stock`**), which inspects incoming item counts and publishes an alert to an **Amazon SNS** topic (`NoStock`) whenever an item's stock reaches `0`. Meanwhile, a serverless web dashboard authenticated via **Amazon Cognito** reads and visualizes live inventory levels directly from DynamoDB.

### 🎯 Objectives

* Create the **`Load-Inventory`** Lambda function (`Python 3.8`) to parse CSV files from Amazon S3 and insert items into **Amazon DynamoDB**.
* Configure an **Amazon S3** bucket with an Event Notification (`All object create events`) to trigger `Load-Inventory`.
* Test data ingestion by uploading `inventory-berlin.csv` and verifying records in DynamoDB and the Cognito-authenticated **Inventory Dashboard**.
* Create an **Amazon SNS** topic (`NoStock`) with an email subscription for low/zero-stock alerts.
* Create the **`Check-Stock`** Lambda function triggered by **DynamoDB Streams** (`Inventory` table) and verify automated out-of-stock email alerts by uploading `inventory-calcutta.csv`.

---

## 🛠️ AWS Services Used

* **AWS Lambda:** Event-driven serverless compute executing `Load-Inventory` (S3 trigger) and `Check-Stock` (DynamoDB Streams trigger).
* **Amazon S3:** Stores uploaded store CSV inventory files and emits object-creation events.
* **Amazon DynamoDB & DynamoDB Streams:** NoSQL database (`Inventory` table) storing item counts and streaming new records to `Check-Stock`.
* **Amazon SNS:** Publishes real-time `Inventory Alert!` email notifications via the `NoStock` topic when stock equals zero.
* **Amazon Cognito:** Provides anonymous federated credentials enabling the static web dashboard to query DynamoDB directly.

---

## 🚀 Step-by-Step Implementation

### Task 1: Creating the `Load-Inventory` Lambda Function

1. Created the **`Load-Inventory`** Lambda function (`Python 3.8`, `Lambda-Load-Inventory-Role`), pasted the Python handler code to download uploaded CSV files from S3 and write records into the `Inventory` DynamoDB table, and deployed the changes.

![Load-Inventory Lambda Function Created](./images/01-load-inventory-created.png) ![Load-Inventory Code Deployed](./images/02-load-inventory-code.png)

---

### Tasks 2 & 3: Configuring the S3 Event Notification & Testing Data Ingestion

1. Created the S3 bucket **`inventory-20261228-12345`** and configured an Event Notification named **`Load-Inventory`** on **All object create events** targeting the `Load-Inventory` Lambda function.

![S3 Bucket Created](./images/03-s3-bucket-created.png) ![S3 Event Notification Configured](./images/04-s3-event-notification.png)

2. Uploaded **`inventory-berlin.csv`** to the S3 bucket, triggering `Load-Inventory` automatically. Verified that all `6` Berlin store items appeared in the **Inventory Dashboard** (via Amazon Cognito) and inside the **`Inventory`** DynamoDB table.

![inventory-berlin.csv Uploaded to S3](./images/05-s3-upload-berlin.png) ![Inventory Dashboard Showing Berlin Data](./images/06-dashboard-berlin.png) ![DynamoDB Inventory Table Items](./images/07-dynamodb-berlin-items.png)

---

### Task 4: Configuring Amazon SNS Notifications (`NoStock`)

1. Created the standard SNS topic **`NoStock`**, subscribed an email endpoint, and confirmed the subscription via email.

![SNS Topic NoStock Created](./images/08-sns-topic-created.png) ![SNS Email Subscription Pending](./images/09-sns-subscription-pending.png) ![SNS Email Subscription Confirmed](./images/10-sns-subscription-confirmed.png)

---

### Tasks 5 & 6: Creating `Check-Stock` with DynamoDB Streams & End-to-End Testing

1. Created the **`Check-Stock`** Lambda function (`Python 3.8`, `Lambda-Check-Stock-Role`), deployed the Python code to inspect DynamoDB `NewImage` stream records for `Count == 0`, and added the **`Inventory` DynamoDB table** as an enabled trigger.

![Check-Stock Lambda Function Created](./images/11-check-stock-created.png) ![Check-Stock Code Deployed](./images/12-check-stock-code.png) ![DynamoDB Trigger Added to Check-Stock](./images/13-dynamodb-trigger-added.png)

2. Uploaded **`inventory-calcutta.csv`** to S3, verified that both **Berlin** and **Calcutta** stores populated in the **Inventory Dashboard** (showing `Echo Show = 0` for Calcutta), and confirmed receipt of the automated SNS alert email: **`Calcutta is out of stock of Echo Show`**.

![inventory-calcutta.csv Uploaded to S3](./images/14-s3-upload-calcutta.png) ![Inventory Dashboard Updated with Calcutta](./images/15-dashboard-calcutta.png) ![SNS Inventory Alert Email Received](./images/16-sns-out-of-stock-email.png)

---

## ✅ Key Takeaways

* **Event-Driven Chaining:** Combining **S3 Event Notifications** and **DynamoDB Streams** with **AWS Lambda** creates a completely decoupled, reactive pipeline where each function follows the single-responsibility principle.
* **Zero-Server Scalability:** Serverless compute scales automatically from a single store upload to concurrent global uploads without pre-provisioning capacity or paying for idle servers.
* **Direct Client Access with Cognito:** Using **Amazon Cognito** allows static web dashboards to securely read data from **Amazon DynamoDB** without a dedicated backend API server.