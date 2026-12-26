# 🚀 Challenge Lab: Automating Infrastructure Deployment with CloudFormation, CodeCommit & CodePipeline

![Starting Architecture](./images/00-starting-architecture.png)

## 📖 Introduction & Scenario

In this challenge lab, I automated the café's infrastructure provisioning, application deployment, and multi-region replication using **Infrastructure as Code (IaC)** and **CI/CD** pipelines on AWS.

Moving away from manual AWS Management Console setups, I authored YAML templates from scratch to deploy a static website on **Amazon S3**, used **AWS CodeCommit** and **AWS CodePipeline** to automate layered network (`CafeNetworkPipeline`) and dynamic application (`CafeAppPipeline`) stack deployments in `us-east-1`, and replicated the entire network and application stack into a second AWS Region (**`us-west-2` / Oregon**) using cross-region parameters and `RegionMap` mappings.

### 🎯 Objectives

* Create an **AWS CloudFormation** template (`S3.yaml`) from scratch via the AWS CLI to provision and configure an **Amazon S3** static website with `DeletionPolicy: Retain`.
* Clone an **AWS CodeCommit** repository (`CFTemplatesRepo`) to version-control CloudFormation templates.
* Automate the deployment and updating of the VPC networking layer (`cafe-network.yaml`) via **AWS CodePipeline (`CafeNetworkPipeline`)** and export cross-stack outputs.
* Define and deploy the dynamic web application layer (`cafe-app.yaml`) via **AWS CodePipeline (`CafeAppPipeline`)** using SSM parameters (`LatestAmiId`), `RegionMap`, and User Data.
* Replicate both the networking and application stacks into **`us-west-2` (Oregon)** using the same reusable CloudFormation templates.

---

## 🛠️ AWS Services Used

* **AWS CloudFormation:** Declarative YAML templates, CLI/Console stack management, cross-stack exports/imports (`Fn::ImportValue`), `Parameters`, `Mappings` (`RegionMap`), and `DeletionPolicy`.
* **AWS CodeCommit:** Git-based version control repository (`CFTemplatesRepo`) storing infrastructure templates.
* **AWS CodePipeline:** Automated CI/CD pipelines (`CafeNetworkPipeline` and `CafeAppPipeline`) triggered on Git commits.
* **Amazon S3:** Static website hosting and template storage for cross-region deployment.
* **Amazon VPC & Amazon EC2:** Multi-region VPC networking and dynamic Apache/PHP/MariaDB web servers.

---

## 🚀 Step-by-Step Implementation

### Challenge 1 (Tasks 1–3): Creating & Updating an S3 Static Website Stack

![S3 CloudFormation Stack Flow](./images/00-s3-stack-flow.png)

1. Authored `S3.yaml` in the VS Code IDE to provision an Amazon S3 bucket and deployed the **`CreateBucket`** stack using the AWS CLI (`aws cloudformation create-stack`).

![CreateBucket Stack Complete](./images/01-s3-stack-complete.png) ![S3 Bucket Created](./images/02-s3-bucket-created.png)

2. Uploaded the café static website assets to the bucket, updated `S3.yaml` with `WebsiteConfiguration` (`IndexDocument: index.html`), `DeletionPolicy: Retain`, and a `WebsiteURL` output, validated the template, and updated the stack (`UPDATE_COMPLETE`).

![Template Validated & Stack Updated](./images/03-s3-validate-update.png) ![CreateBucket Update Complete](./images/04-s3-stack-updated.png)

3. Verified that the café static website loaded directly from the S3 website endpoint.

![Café Static Website Live on S3](./images/05-s3-static-website.png)

---

### Challenge 2 (Task 4): Cloning the AWS CodeCommit Repository

* Cloned the **`CFTemplatesRepo`** repository from **AWS CodeCommit** into the IDE workspace using Git (`git clone`) and verified branch tracking (`main`).

![CodeCommit Authentication Prompt](./images/06-codecommit-auth.png) ![Cloned CFTemplatesRepo](./images/07-git-clone-repo.png)

---

### Challenge 3 (Tasks 5–7): Automated CI/CD Network & Application Deployment

![CodePipeline CloudFormation Flow](./images/00-codepipeline-flow.png)

1. **Automated Network Stack (`CafeNetworkPipeline`):**
   * Created `templates/cafe-network.yaml`, committed it to CodeCommit, and pushed the changes—automatically triggering **`CafeNetworkPipeline`** to deploy **`update-cafe-network`** and provision **`Cafe VPC`**.

![CafeNetworkPipeline Succeeded](./images/08-network-pipeline-succeeded.png) ![update-cafe-network Stack Complete](./images/09-network-stack-complete.png) ![Cafe VPC Created](./images/10-cafe-vpc-created.png)

2. **Exported Cross-Stack Outputs:**
   * Added `Outputs` (`PublicSubnet` and `VpcId` with export names `update-cafe-network-SubnetID` and `update-cafe-network-VpcID`) to `cafe-network.yaml` and pushed via Git to trigger an automated stack update (`UPDATE_COMPLETE`).

![update-cafe-network Outputs Exported](./images/11-network-stack-outputs.png)

3. **Automated Application Stack (`CafeAppPipeline`):**
   * Configured `templates/cafe-app.yaml` with an `InstanceType` parameter, `LatestAmiId` SSM lookup, `RegionMap` key-pair mapping, `CafeSG` security group, and User Data bootstrapping Apache, PHP, MariaDB, and the Café web app.
   * Validated the template (`aws cloudformation validate-template`) and pushed to CodeCommit, triggering **`CafeAppPipeline`** to deploy **`update-cafe-app`** and launch the **`Cafe Web Server`** EC2 instance (`i-0066438a46944ce70`) in `us-east-1`.

![cafe-app.yaml Template Validated](./images/12-app-template-validated.png) ![CafeAppPipeline Succeeded](./images/13-app-pipeline-succeeded.png) ![update-cafe-app Stack Complete](./images/14-app-stack-complete.png) ![Cafe Web Server Running in us-east-1](./images/15-cafe-ec2-east.png)

---

### Challenge 4 (Task 7): Multi-Region Replication to `us-west-2` (Oregon)

1. **Replicated Network Layer via CLI:** Executed `aws cloudformation create-stack --region us-west-2` using the exact same `cafe-network.yaml` template to provision **`update-cafe-network`** in **US West (Oregon)**.

![Deploy Network Stack to us-west-2 via CLI](./images/16-cli-deploy-oregon-network.png) ![Network Stack Complete in Oregon](./images/17-oregon-network-complete.png)

2. **Created Oregon Key Pair & Replicated Application Layer:**
   * Created the **`cafe-oregon`** key pair in `us-west-2` (matching the `RegionMap` entry in `cafe-app.yaml`).
   * Uploaded `cafe-app.yaml` to S3 and launched **`update-cafe-app`** in **`us-west-2`** with `InstanceType = t3.micro`, confirming **`CREATE_COMPLETE`** and multi-region café deployment.

![cafe-oregon Key Pair Created](./images/18-oregon-key-pair.png) ![update-cafe-app Complete in Oregon](./images/19-oregon-app-complete.png)

---

## ✅ Key Takeaways

* **GitOps & CI/CD for Infrastructure:** Integrating **AWS CodeCommit** with **AWS CodePipeline** and **AWS CloudFormation** turns every `git push` into an automated, auditable infrastructure deployment.
* **Portable Multi-Region Templates:** Combining `Parameters` (`InstanceType`), SSM dynamic lookups (`LatestAmiId`), and `Mappings` (`RegionMap`) allows identical CloudFormation templates to deploy across multiple AWS Regions (`us-east-1` and `us-west-2`) without code changes.
* **Modular Stack Dependencies:** Exporting VPC and Subnet IDs from the networking stack (`Fn::ImportValue`) decouples network management from application updates.