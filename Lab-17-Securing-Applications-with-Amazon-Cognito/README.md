# 🔐 Guided Lab: Securing Applications by Using Amazon Cognito

![Final Architecture](./images/00-final-architecture.png)

## 📖 Introduction & Scenario

In this guided lab, I implemented end-to-end **authentication** and **authorization** for the **Birds** web application (hosted on **Amazon S3** behind **Amazon CloudFront**, with a Node.js backend on **AWS Cloud9** and a **DynamoDB** database) using **Amazon Cognito**.

First, I configured an **Amazon Cognito User Pool** (`bird_app`) with role-based user groups (`Administrators`) to protect restricted application pages (`SIGHTINGS` and `SITEADMIN`). Next, I integrated an **Amazon Cognito Identity Pool** (`bird_app_id_pool`) to exchange authenticated user tokens for temporary AWS IAM credentials, enabling authorized users to query the `BirdSightings` **Amazon DynamoDB** table directly.

### 🎯 Objectives

* Deploy and configure the Birds web application on **Amazon S3**, **Amazon CloudFront**, and **AWS Cloud9**.
* Create an **Amazon Cognito User Pool** (`bird_app`), configure OAuth 2.0/OIDC settings, and create standard (`testuser`) and admin (`admin` in `Administrators` group) users.
* Integrate the frontend (`config.js`) and Node.js backend (`package.json`) with the User Pool for authentication and RBAC.
* Configure an **Amazon Cognito Identity Pool** (`bird_app_id_pool`) and update `auth.js` to issue temporary AWS IAM credentials for querying **Amazon DynamoDB**.

### 🏗️ Starting & Intermediate Architecture

![Starting Architecture](./images/00-starting-architecture.png) ![Intermediate User Pool Architecture](./images/00-intermediate-architecture.png)

---

## 🛠️ AWS Services Used

* **Amazon Cognito (User Pools & Identity Pools):** User directory, managed login UI, JWT token issuance, and temporary AWS credential exchange.
* **Amazon S3 & Amazon CloudFront:** Hosts and securely delivers the static frontend assets over HTTPS.
* **AWS Cloud9:** Hosts the Node.js backend API server (`port 8080`).
* **Amazon DynamoDB:** NoSQL database (`BirdSightings` table) accessed via temporary IAM credentials.
* **AWS IAM:** Authenticated role (`bird-app-student-role`) granting scoped DynamoDB permissions.

---

## 🚀 Step-by-Step Implementation

### Tasks 1 & 2: Preparing the Environment & Reviewing Initial Behavior

1. Downloaded and extracted the application code in **AWS Cloud9**, ran `setup.sh` to provision the S3 bucket and CloudFront distribution, updated `website/scripts/config.js` with the CloudFront domain, uploaded the frontend to S3, and started the Node.js server.

![Initial config.js](./images/01-initial-config.png) ![CloudFront Distribution Enabled](./images/02-cloudfront-enabled.png)

2. Opened the CloudFront URL (`https://d1fcep5fjkggnz.cloudfront.net`) and confirmed the public Home page loaded while attempting to log into `SIGHTINGS` returned `"You do not have access to cognito"`.

![Birds Home Page](./images/03-birds-home-page.png) ![Cognito Not Configured Alert](./images/04-no-cognito-access.png)

---

### Task 3: Configuring the Amazon Cognito User Pool

1. **Created & Renamed User Pool:** Created a user pool with app client `bird_app_client`, set the callback URL to `https://d1fcep5fjkggnz.cloudfront.net/callback.html`, and renamed the pool to **`bird_app`** (`us-east-1_mWiV6RxG4`).

![User Pool Created](./images/05-user-pool-created.png) ![User Pool Renamed to bird_app](./images/06-user-pool-renamed.png)

2. **Configured OAuth & Authentication Flows:** Enabled **Authorization code grant** and **Implicit grant** with **Email** and **OpenID** scopes, and enabled **`ALLOW_USER_PASSWORD_AUTH`**.

![Managed Login OAuth Configuration](./images/07-oauth-config.png) ![App Client Auth Flows](./images/08-auth-flows.png)

3. **Created Users & Administrators Group:** Created `testuser` and `admin`, created the **`Administrators`** group, and added `admin` to it.

![Cognito Users Created](./images/09-cognito-users.png) ![Administrators Group](./images/10-admin-group.png) ![Admin Added to Group](./images/11-admin-in-group.png)

---

### Tasks 4 & 5: Integrating & Testing User Pool Authentication

1. Updated `website/scripts/config.js` with the Cognito domain prefix, User Pool ID, App Client ID, and CloudFront distribution ID, then synced the updated files to S3.
2. Updated `node_server/package.json` with `USER_POOL_ID_STR=us-east-1_mWiV6RxG4` and restarted the Node.js server.

![Updated config.js with Cognito](./images/12-updated-config.png) ![Updated package.json](./images/13-updated-package-json.png)

3. **Tested Authentication & Role-Based Access:**
   * Verified `SIGHTINGS` now prompts for login; signed in as **`testuser`** and successfully viewed student bird sightings.

![Sightings Login Required](./images/14-sightings-login-required.png) ![Logged in as testuser](./images/15-sightings-testuser.png)

* Signed in as **`admin`** via `SITEADMIN` and verified administrator access was granted.

![Logged in as Admin](./images/16-siteadmin-logged-in.png)

---

### Tasks 6, 7 & 8: Configuring & Testing the Cognito Identity Pool

1. **Configured Identity Pool (`bird_app_id_pool`):** Linked `bird_app` and `bird_app_client` as an identity provider under *User access*, assigning the **`bird-app-student-role`** IAM role to authenticated users.

![Identity Pool Configuration](./images/17-identity-pool.png)

2. **Updated Application Code:** Uncommented `COGNITO_IDENTITY_POOL_ID_STR` in `config.js`, configured `AWS.CognitoIdentityCredentials` in `website/scripts/auth.js`, and re-uploaded the frontend to S3.
3. **Validated Temporary AWS Credentials & DynamoDB Access:** Navigated to the **`REPORT`** page as `admin` and clicked **VALIDATE MY TEMPORARY AWS CREDENTIALS**, confirming successful connection to the **`BirdSightings`** DynamoDB table (`0 rows`).

![Temporary AWS Credentials Validated](./images/18-dynamodb-credentials-validated.png)

---

## ✅ Key Takeaways

* **Authentication vs. Authorization:** **Cognito User Pools** handle user sign-in and issue JWT tokens (Authentication), while **Cognito Identity Pools** exchange those tokens for temporary AWS IAM credentials to access AWS services like **DynamoDB** (Authorization).
* **Role-Based Access Control (RBAC):** Cognito User Pool Groups (`Administrators`) embed group claims inside JWT tokens, enabling fine-grained access control in the application.
* **Zero Hard-Coded AWS Keys:** Exchanging tokens for short-lived IAM credentials eliminates the need to store static AWS access keys in client-side or server-side code.