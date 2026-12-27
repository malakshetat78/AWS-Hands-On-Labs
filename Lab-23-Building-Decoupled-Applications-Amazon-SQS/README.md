# 📨 Guided Lab: Building Decoupled Applications by Using Amazon SQS & Amazon SNS

![Final Decoupled Architecture](./images/00-final-decoupled-architecture.png)

## 📖 Introduction & Scenario

In this guided lab, I refactored a tightly coupled image-processing application into a scalable, fault-tolerant, **loosely coupled (decoupled)** event-driven architecture on AWS using **Amazon Simple Queue Service (Amazon SQS)**, **Amazon Simple Notification Service (Amazon SNS)**, and **Amazon S3 Event Notifications**.

* **Phase 1 (Tightly Coupled):** The Node.js web server communicated synchronously and directly with the application server to resize and tint uploaded images, creating a single point of failure and blocking bottleneck.
* **Phase 2 (Decoupled Architecture):** Uploads to **Amazon S3** automatically trigger an **S3 Event Notification** to an **Amazon SNS** topic (`uploadnotification`), which fans out messages simultaneously to an **Amazon SQS** queue (`ImageApp`) for asynchronous polling by the application server and to an **Email** subscriber for real-time notifications.

### 🎯 Objectives

* Deploy and test a tightly coupled two-tier Node.js image-processing application (**Phase 1**).
* Provision an **Amazon SQS** standard queue (`ImageApp`) and an **Amazon SNS** topic (`uploadnotification`) with an S3 publish access policy.
* Configure **Amazon S3 Event Notifications** (`SendtoSns`) on object creation events to publish to SNS.
* Subscribe both the **SQS queue** and an **Email endpoint** to the SNS topic (fan-out pattern).
* Run the decoupled **Phase 2** application, poll SQS messages asynchronously to process images, and verify email notifications for both raw uploads and processed (`_300_300.png`) images.

### 🏗️ Starting & Phase 1 Architecture

![Starting Architecture](./images/00-starting-architecture.png) ![Phase 1 Tightly Coupled Architecture](./images/00-phase1-tightly-coupled.png)

---

## 🛠️ AWS Services Used

* **Amazon SQS:** Decouples the web tier from the processing tier by buffering image-processing jobs (`ImageApp` queue).
* **Amazon SNS:** Implements pub/sub fan-out messaging (`uploadnotification` topic) to trigger both SQS queuing and email alerts.
* **Amazon S3:** Stores original and tinted/resized (`300x300`) images and emits `All object create events` notifications.
* **Amazon EC2 (Lab IDE):** Hosts the Node.js web servers (`ports 8008 / 8007`) and image-processing application servers (`ports 8009 / 8010`).
* **Amazon DynamoDB:** Tracks image metadata and real-time processing status across pipeline stages.

---

## 🚀 Step-by-Step Implementation

### Phase 1 (Tasks 1 & 2): Tightly Coupled Application

1. Connected to the **Lab IDE**, installed dependencies for `web_server_1` and `app_server_1`, configured S3 bucket permissions, and updated `config.js` with the EC2 Public IP and Phase 1 S3 bucket name.

![Phase 1 S3 Public Access Settings](./images/01-phase1-s3-access.png) ![Phase 1 Frontend config.js](./images/02-phase1-config.png)

2. Started the web server (`port 8008`) and application server (`port 8009`), accessed the **Image Tinter** web UI, uploaded a test image, and confirmed synchronous resizing and tinting.

![Phase 1 Web Server Running on 8008](./images/03-phase1-web-server.png) ![Phase 1 App Server Running on 8009](./images/04-phase1-app-server.png) ![Phase 1 Image Tinter UI](./images/05-phase1-ui-initial.png) ![Phase 1 Tinted Image Processed](./images/06-phase1-tinted-result.png)

---

### Phase 2 (Tasks 3–7): Configuring SQS, SNS & S3 Event Notifications

1. Installed dependencies for `web_server_2` and `app_server_2` in the Lab IDE.

![Phase 2 Web Server Dependencies Installed](./images/07-phase2-web-install.png) ![Phase 2 App Server Dependencies Installed](./images/08-phase2-app-install.png)

2. **Created Amazon SQS Queue:** Provisioned the **`ImageApp`** standard queue (`https://sqs.us-east-1.amazonaws.com/982396554946/ImageApp`).

![SQS Queue ImageApp Created](./images/09-sqs-queue-created.png)

3. **Created Amazon SNS Topic & Access Policy:** Created the **`uploadnotification`** standard topic and updated its JSON access policy to grant `s3.amazonaws.com` `SNS:Publish` permission from the Phase 2 S3 bucket.

![Create SNS Topic uploadnotification](./images/10-sns-create-topic.png) ![SNS Topic Created](./images/11-sns-topic-created.png) ![SNS Topic Access Policy Updated](./images/12-sns-access-policy.png)

4. **Configured S3 Event Notification & Subscriptions:**
   * Enabled bucket access and created an S3 Event Notification named **`SendtoSns`** for **All object create events** targeting **`uploadnotification`**.
   * Subscribed the **`ImageApp`** SQS queue and an **Email** endpoint to `uploadnotification` and confirmed the email subscription.

![Phase 2 S3 Public Access Settings](./images/13-phase2-s3-access.png) ![S3 Event Notification SendtoSns](./images/14-s3-event-notification.png) ![SQS Subscribed to SNS Topic](./images/15-sqs-sns-subscription.png) ![SNS Email Subscription Confirmation](./images/16-sns-email-confirm.png)

---

### Phase 2 (Tasks 8 & 9): Running & Testing the Decoupled Application

1. Updated `config.js` across the Phase 2 browser, web server, and app server tiers with the EC2 IP, Phase 2 S3 bucket, and `ImageApp` SQS URL, then started `web_server_2` (`port 8007`) and `app_server_2` (`port 8010`).

![Phase 2 Web Server Running on 8007](./images/17-phase2-web-server.png) ![Phase 2 App Server Running on 8010](./images/18-phase2-app-server.png)

2. Opened **Image Tinter (Improved)** (`http://<EC2IP>:8007`), enabled **Images Lookup**, and uploaded an image—verifying it was stored in S3 (`1. Sent to S3`) while awaiting asynchronous queue processing.

![Phase 2 Image Tinter Improved UI](./images/19-phase2-ui-initial.png) ![Image Uploaded and Queued in S3](./images/20-phase2-image-uploaded.png)

3. Clicked **Poll SQS** to consume the queued message from `ImageApp`, confirming the application server processed, resized (`300x300`), and tinted the image independently, and verified receipt of the **AWS Notifications** email for the processed `_300_300.png` object.

![Phase 2 Decoupled Tinted Image Rendered](./images/21-phase2-tinted-result.png) ![SNS Email Notification for Processed Image](./images/22-sns-processed-email.png)

---

## ✅ Key Takeaways

* **Eliminating Tight Coupling:** Replacing direct HTTP calls between the web server and application server with an **Amazon SQS** queue ensures that temporary spikes or worker downtime never cause dropped requests or user-facing errors.
* **Event-Driven Fan-Out Pattern:** Combining **S3 Event Notifications** with **Amazon SNS** allows a single S3 upload event to trigger multiple independent downstream workflows (SQS background processing + Email alerts) with zero changes to the upload code.
* **Independent Scaling & Resilience:** Because the web tier and worker tier communicate solely through SQS, each tier can scale independently based on queue depth (`ApproximateNumberOfMessagesVisible`).