---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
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

### Week 3 Objectives:

- Complete learning and hands-on practice with Site-to-Site VPN virtual private network connectivity on AWS.
- Attend the AI technology event (AWS AI Event) to broaden practical perspectives on AI applications on the cloud platform.
- Get familiar with the Amazon S3 object storage service and the Amazon CloudFront global content delivery service.
- Grasp core concepts of DevOps workflows and supporting tool ecosystems on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Complete Site-to-Site VPN Hands-on:** <br>&emsp; + Learn the network connection model from a simulated On-premises environment to an AWS VPC via Customer Gateway and Virtual Private Gateway. <br>&emsp; + Configure routing (Route Propagation) and test communication between the two network environments. | 25/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html> |
| Tue | - **Attend AWS AI Event:** <br>&emsp; + Listen to sessions on AI/Generative AI application trends on the AWS platform. <br>&emsp; + Gain an overview of key AWS AI services and take notes on practical insights for learning direction. | 29/09/2026 | 29/09/2026 | |
| Wed | - **Learn and Practice Basics with Amazon S3:** <br>&emsp; + Learn core S3 concepts such as Buckets, Objects, Storage Classes, and access permission mechanisms (Bucket Policy, Block Public Access). <br>&emsp; + **Hands-on:** Create an S3 Bucket, upload files to the system, and test basic Static Website Hosting configuration. | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| Thu | - **Learn and Configure Amazon CloudFront:** <br>&emsp; + Learn CDN (Content Delivery Network) concepts and Caching mechanisms at Edge Locations to reduce page load latency. <br>&emsp; + **Hands-on:** Create a CloudFront Distribution connected to the created S3 Bucket and test data access via the CloudFront domain name. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| Fri | - **Learn DevOps Workflow Overview:** <br>&emsp; + Study basic concepts of DevOps culture, CI/CD (Continuous Integration and Continuous Deployment) workflows, and Infrastructure as Code (IaC). <br>&emsp; + Gain an overview of AWS DevOps supporting services (such as CodeCommit, CodeBuild, CodeDeploy, CodePipeline). | 02/10/2026 | 02/10/2026 | <https://www.geeksforgeeks.org/devops/introduction-to-devops/> <br> <https://aws.amazon.com/vi/devops/> |

### Week 3 Achievements:

- **Completed basic hybrid network connectivity:** Understood how Site-to-Site VPN connections work, how to set up gateway components and route tables to securely connect external infrastructure with a VPC on AWS.
- **Broadened perspective on AI on the Cloud:** Through the AWS AI Event, grasped the big picture of how enterprises apply artificial intelligence on the cloud platform, thereby better shaping services to explore in the next phase.
- **Mastered static content storage and delivery operations:** Learned how to create and manage data on Amazon S3 and combine it with Amazon CloudFront to accelerate static content access securely instead of exposing the S3 Bucket directly to the public.
- **Understood foundations of DevOps workflows:** Grasped the core goal of DevOps in automating software development and operations processes, laying the groundwork for approaching CI/CD tools in upcoming weeks.