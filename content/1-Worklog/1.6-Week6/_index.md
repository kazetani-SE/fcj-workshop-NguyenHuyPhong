---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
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

### Week 6 Objectives:

- Initialize the source code structure, set up version control (Git), and divide initial tasks for the group project.
- Gain an overview of network connectivity methods and system integration services on AWS (AWS Networking & Connectivity).
- Systematize foundational knowledge across common AWS Storage and Database service groups to select suitable solutions for the project.
- Get familiar with the AWS Artificial Intelligence (AI) and Machine Learning (ML) service ecosystem at an introductory level.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Initialize Group Project (Setup Project):** <br>&emsp; + Create a GitHub repository, agree on branch naming conventions, and set up the folder structure for Frontend/Backend. <br>&emsp; + Set up the local development environment and assign basic functional modules to each team member. | 19/10/2026 | 19/10/2026 | |
| Tue | - **Learn About AWS Connectivity:** <br>&emsp; + Study an overview of connection methods across VPCs and external networks such as VPC Peering, Transit Gateway, and AWS PrivateLink. <br>&emsp; + Compare pros, cons, and use cases of each connectivity solution for scaling the system. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-peering.html> <br> <https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/introduction.html> |
| Wed | - **Learn AWS Storage Service Group Overview:** <br>&emsp; + Clearly distinguish the 3 main storage types: Object Storage (Amazon S3), Block Storage (Amazon EBS), and File Storage (Amazon EFS). <br>&emsp; + Explore S3 Storage Classes to optimize costs for infrequently accessed data. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/storage-services.html> |
| Thu | - **Learn AWS Database Service Group Overview:** <br>&emsp; + Compare differences between relational databases (Amazon RDS, Amazon Aurora) and non-relational NoSQL databases (Amazon DynamoDB). <br>&emsp; + Evaluate and finalize the database choice suited to the group project's data structure. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html> |
| Fri | - **Learn AI and Machine Learning Overview (AI & ML):** <br>&emsp; + Explore the big picture of AWS AI/ML services across 3 layers: ML infrastructure, model-building platforms (Amazon SageMaker), and ready-to-use AI API services (Amazon Bedrock, Rekognition, Comprehend). <br>&emsp; + Discuss ideas on whether a simple AI feature can be integrated into the group project. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/machine-learning.html> |

### Week 6 Achievements:

- **Prepared the foundation for the group project:** Initialized the source code repository, aligned on team workflows, and set up the development environment to begin feature implementation.
- **Broadened perspective on AWS network architecture:** Understood how VPCs communicate with each other via VPC Peering or Transit Gateway, moving beyond a single isolated VPC as in earlier weeks.
- **Grasped the big picture of Storage and Database:** Distinguished when to use S3, EBS, or EFS for storage needs, as well as selection criteria between RDS (SQL) and DynamoDB (NoSQL) for specific data types.
- **Approached cloud AI/ML concepts:** Learned the names and basic functions of popular AI services such as Amazon Bedrock and Amazon Rekognition, opening new directions for upgrading application features later on.