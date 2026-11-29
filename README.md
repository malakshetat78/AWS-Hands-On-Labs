# AWS Hands-On Labs ☁️

Hands-on AWS lab documentation focused on cloud infrastructure, identity and access management, security, networking, and DevOps practices.

Each lab includes its objective, implementation workflow, screenshots, validation evidence, and security takeaways.

## Labs

| # | Lab | Topics |
| --- | --- | --- |
| 01 | [IAM Administrator & Billing Access](01-IAM-Administrator-Billing-Access/README.md) | IAM users, `AdministratorAccess`, account-level billing access, verification |
| 02 | [AWS IAM Users, Groups, and Access Control](Lab-02-AWS-IAM/README.md) | IAM groups, least privilege, EC2 access testing, SCP troubleshooting |
| 03 | [Build a VPC and Launch a Web Server](Lab-03-VPC-Web-Server/README.md) | VPC, public and private subnets, route tables, security groups, EC2 |
| 04 | [Introduction to Amazon EC2](Lab-04-Introduction-to-EC2/README.md) | EC2, Apache, security groups, instance monitoring, resizing, stop protection |
| 05 | [Working with Amazon EBS](Lab-05-Amazon-EBS/README.md) | EBS volumes, EC2, snapshots, data recovery |
| 06 | [Elastic Load Balancing and EC2 Auto Scaling](Lab-06-Elastic-Load-Balancing-and-Auto-Scaling/README.md) | AMIs, Application Load Balancer, target health, launch templates, Auto Scaling, CloudWatch |
| 07 | [AWS Lambda Scheduled EC2 Stop](Lab-07-AWS-Lambda-EC2-Stop-Automation/README.md) | Lambda, Python, EventBridge, boto3, EC2, CloudWatch |
| 08 | [Amazon RDS Multi-AZ MySQL](Lab-08-Amazon-RDS-Multi-AZ-MySQL/README.md) | RDS for MySQL, Multi-AZ deployment, DB subnet groups, security groups, web application testing |

## Documentation Format

Each lab is organized into an individual folder with a `README.md` and supporting screenshots. The documentation focuses on **what was configured, why it matters, and how the result was verified**.

## Security Notes

- Credentials, access keys, and tokens must never be committed.
- Sensitive information in screenshots should be redacted before publication.
- Administrative access should be restricted and protected by MFA.
- IAM Administrator access is not equivalent to root-user access.

> These labs document controlled learning activities. Follow least-privilege and cost-monitoring practices in real AWS environments.
