---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

<style>
table {
  width: 100%;
  table-layout: fixed;
}
th:nth-child(1), td:nth-child(1) { width: 7%; }
th:nth-child(2), td:nth-child(2) { width: 53%; }
th:nth-child(3), td:nth-child(3) { width: 12%; }
th:nth-child(4), td:nth-child(4) { width: 12%; }
th:nth-child(5), td:nth-child(5) { width: 16%; word-break: break-all; }
</style>

### Week 7 Objectives:

- Gain an overview of core management service groups on AWS: Data Analytics, Security, Monitoring, Governance & Compliance, and the supporting ecosystem.
- Begin provisioning real infrastructure on AWS and developing initial features for the group project.
- Choose an in-depth topic and start researching technical documentation to prepare for writing the first Blog post.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Learn Data Analytics & AWS Security:** <br>&emsp; + Grasp an overview of basic data processing and analytics flows on AWS (Amazon Athena, AWS Glue, Amazon QuickSight). <br>&emsp; + Explore core security layers protecting applications and data (AWS WAF, AWS Shield, AWS KMS, Amazon GuardDuty). | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/analytics.html> <br> <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-services.html> |
| Tue | - **Learn Monitoring, Governance & Support:** <br>&emsp; + Learn how to track logs, performance, and activity history via CloudWatch and CloudTrail. <br>&emsp; + Gain an overview of centralized account management (AWS Organizations, AWS Config) and the AWS Marketplace / Partner Network ecosystem. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> <br> <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html> |
| Wed | - **Code Project (Provision AWS Infrastructure):** <br>&emsp; + Initialize network infrastructure (VPC, Public/Private Subnets, Security Groups) for the group project. <br>&emsp; + Create an RDS database, an S3 bucket, and configure connections for the development environment. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| Thu | - **Research Topic for Blog 1:** <br>&emsp; + Select a deep technical topic for the first Blog post. <br>&emsp; + Read in-depth documentation, analyze operating mechanisms, and review real-world use cases to create a detailed outline. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/> |
| Fri | - **Code Project (Feature Development):** <br>&emsp; + Continue coding core APIs and business modules for the group project. <br>&emsp; + Test connections between the Backend source code and the newly provisioned AWS infrastructure. | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/sdk-for-java/> |

### Week 7 Achievements:

- **Completed the big picture of management on AWS:** Understood the role of each service group from data analytics and multi-layer security to monitoring and account governance, helping clarify how a cloud system is operated safely.
- **Brought group project infrastructure online:** Finished setting up the network environment, database, and storage on AWS, creating a foundation for the team to start coding and integrating real services.
- **Shaped content for Blog 1:** Defined a clear technical topic, gathered sufficient source documentation from AWS Docs, and built a detailed outline for the article.