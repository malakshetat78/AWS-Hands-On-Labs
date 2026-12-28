# ⚡ Challenge Lab: Implementing a Serverless Architecture for the Café

![Final Serverless Architecture](./images/00-final-architecture.png)

## 📖 Introduction & Scenario

In this challenge lab, I decoupled daily sales reporting from the café's production web server by designing and deploying a fully **Serverless, Event-Driven Architecture** on AWS using **AWS Lambda**, **Amazon EventBridge**, **Amazon SNS**, and **Amazon RDS**.

Previously, running a daily cron job on the EC2 web server degraded customer-facing performance during peak hours, while provisioning a dedicated 24/7 EC2 instance for a short daily report would be cost-prohibitive. To solve this, I deployed two Python `3.13` Lambda functions—one inside the private **Amazon VPC** (`salesAnalysisReportDataExtractor`) to securely query sales records from **Amazon RDS**, and an orchestrator function (`salesAnalysisReport`) to format the daily report and publish it via **Amazon SNS** on an automated **Amazon EventBridge** schedule.

### 🎯 Objectives

* Create a dedicated security group (`LambdaSG`) and update `DB-SG` to permit MySQL (`port 3306`) connections from Lambda inside `Lab VPC`.
* Deploy **`salesAnalysisReportDataExtractor`** (`Python 3.13`) inside private subnets (`Private Subnet 1` & `Private Subnet 2`) to extract sales data from Amazon RDS.
* Deploy **`salesAnalysisReport`** (`Python 3.13`) to orchestrate report generation and publish messages to Amazon SNS.
* Create an **Amazon SNS** topic (`SalesReportTopic`), configure its ARN as a Lambda environment variable (`topicARN`), and verify an email subscription.
* Test the end-to-end serverless reporting pipeline and schedule daily execution using an **Amazon EventBridge** cron rule (`DailySalesReportRule`).

### 🏗️ Starting Architecture

![Starting Architecture](./images/00-starting-architecture.png)

---

## 🛠️ AWS Services Used

* **AWS Lambda:** Executes serverless Python `3.13` functions (`salesAnalysisReportDataExtractor` and `salesAnalysisReport`) on demand with zero idle server costs.
* **Amazon VPC & Security Groups:** Isolates the data-extractor Lambda function inside private subnets with Elastic Network Interfaces (ENIs) and least-privilege Security Group chaining (`LambdaSG` $\rightarrow$ `DB-SG`).
* **Amazon RDS (MySQL):** Stores the café's relational order and sales records.
* **Amazon SNS:** Delivers formatted daily sales reports via email notifications (`SalesReportTopic`).
* **Amazon EventBridge:** Triggers the reporting Lambda function automatically every day at `14:00 UTC` via a cron schedule (`0 14 * * ? *`).

---

## 🚀 Step-by-Step Implementation

### Tasks 1 & 2: Configuring VPC Security & Creating `salesAnalysisReportDataExtractor`

1. Created **`LambdaSG`** (`sg-02175f7f87d34dcd6`) in `Lab VPC` and added an inbound rule to **`DB-SG`** (`sg-0c536a9c1d560f693`) allowing **MYSQL/Aurora (`TCP 3306`)** exclusively from `LambdaSG`.

![LambdaSG Security Group Created](./images/01-lambda-sg-created.png) ![DB-SG Updated for Lambda Access](./images/02-db-sg-updated.png)

2. Created the **`salesAnalysisReportDataExtractor`** Lambda function (`Python 3.13`, `salesAnalysisReportDERole`) attached to **`Lab VPC`** across **`Private Subnet 1`** and **`Private Subnet 2`** with `LambdaSG`.

![DataExtractor Lambda Function Created](./images/03-extractor-lambda-created.png) ![DataExtractor VPC & Subnet Configuration](./images/04-extractor-vpc-config.png)

3. Uploaded `salesAnalysisReportDataExtractor.zip` (containing the `package` dependencies and `rds-global-bundle.pem` SSL certificate) and configured the handler (`salesAnalysisReportDataExtractor.lambda_handler`), memory (`128 MB`), and timeout (`30 secs`).

![DataExtractor Source Code Uploaded](./images/05-extractor-code-uploaded.png)

---

### Task 3: Creating `salesAnalysisReport` Lambda Function

1. Created the **`salesAnalysisReport`** Lambda function (`Python 3.13`, `salesAnalysisReportRole`), uploaded `salesAnalysisReport.zip`, and configured the handler (`salesAnalysisReport.lambda_handler`), memory (`128 MB`), and timeout (`30 secs`).

![SalesAnalysisReport Lambda Function Created](./images/06-report-lambda-created.png) ![SalesAnalysisReport Source Code](./images/07-report-code-uploaded.png) ![SalesAnalysisReport Runtime Settings](./images/08-report-runtime-settings.png) ![SalesAnalysisReport General Configuration](./images/09-report-general-config.png)

---

### Tasks 4, 5 & 6: Configuring Amazon SNS & Testing the Reporting Pipeline

1. Created the standard SNS topic **`SalesReportTopic`** (`Display name: Sales Report Topic`).

![SNS Topic SalesReportTopic Created](./images/10-sns-topic-created.png)

2. Added the **`topicARN`** environment variable to `salesAnalysisReport` pointing to `arn:aws:sns:us-east-1:214824400405:SalesReportTopic`.

![Lambda Environment Variable topicARN](./images/11-lambda-env-var.png)

3. Created and confirmed an **Email** subscription to `SalesReportTopic`, then executed a synchronous test event (`SalesReportTest`) on `salesAnalysisReport`, verifying **`Executing function: succeeded`** and delivery of the daily sales report email.

![SNS Email Subscription Confirmed](./images/12-sns-subscription-confirmed.png) ![Lambda Test Event Configured](./images/13-lambda-test-event.png) ![Lambda Execution Succeeded](./images/14-lambda-test-succeeded.png)

---

### Task 7: Automating Daily Execution with Amazon EventBridge

* Created an **Amazon EventBridge** scheduled rule named **`DailySalesReportRule`** with cron expression **`0 14 * * ? *`** (`14:00 UTC` daily) targeting the `salesAnalysisReport` Lambda function via `mySchedulerRole`.

![EventBridge Cron Schedule Pattern](./images/15-eventbridge-cron-pattern.png) ![EventBridge Rule DailySalesReportRule Enabled](./images/16-eventbridge-rule-created.png)

---

## ✅ Key Takeaways

* **Cost-Effective Serverless Compute:** Replacing a 24/7 reporting server or resource-heavy cron job with **AWS Lambda** eliminates idle compute costs while protecting web tier performance.
* **Secure Private Database Access:** Attaching a Lambda function to private VPC subnets with ENIs and Security Group referencing (`LambdaSG` $\rightarrow$ `DB-SG`) enables secure queries against **Amazon RDS** without exposing the database to the internet.
* **Event-Driven Automation:** Combining **Amazon EventBridge** cron schedules with **AWS Lambda** and **Amazon SNS** creates a hands-off, reliable daily reporting workflow.