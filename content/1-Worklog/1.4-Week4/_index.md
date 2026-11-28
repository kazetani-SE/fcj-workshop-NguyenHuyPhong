---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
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

### Week 4 Objectives:

- Understand the process of deploying a basic Backend application (`.jar` file) onto an Amazon EC2 virtual server.
- Learn how to launch a relational database on Amazon RDS and securely connect it to the Backend on EC2.
- Practice deploying the Frontend interface as a Static Website on Amazon S3 and connecting it to call APIs on the Backend.
- Get familiar with the Amazon CloudWatch system monitoring service and understand how to use static IP addresses (Elastic IP) when operating applications.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Deploy Backend Application (`.jar`) to EC2:** <br>&emsp; + Install an appropriate Java (JDK) environment on the EC2 server. <br>&emsp; + Upload the packaged `.jar` file to the server, open the corresponding Port in the Security Group, and run a test of the application. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| Tue | - **Create and Connect Amazon RDS:** <br>&emsp; + Gain an overview of the managed database service Amazon RDS. <br>&emsp; + Create a basic DB Instance (MySQL/PostgreSQL) in a Private Subnet, configure the Security Group to allow EC2 access, and connect it successfully to the Backend application. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html> |
| Wed | - **Deploy Frontend to S3 and Connect to Backend:** <br>&emsp; + Build the Frontend source code into static files and upload them to an Amazon S3 Bucket with Static Website Hosting enabled. <br>&emsp; + Configure the API endpoint address and handle basic CORS so the Frontend on S3 can communicate with the Backend running on EC2. | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |
| Thu | - **Get Familiar with and Monitor Using Amazon CloudWatch:** <br>&emsp; + Learn how CloudWatch collects metrics such as CPU and Network for EC2 and RDS. <br>&emsp; + Try creating a basic alarm (CloudWatch Alarm) that sends email notifications when CPU utilization exceeds a set threshold. | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| Fri | - **Use Elastic IP to Fix the Deployment Address:** <br>&emsp; + Understand the issue of Public IP changes whenever an EC2 instance is restarted (Stop/Start). <br>&emsp; + Allocate an Elastic IP address, associate it with the EC2 instance running the Backend, and update connection configurations for stability. | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html> |

### Week 4 Achievements:

- **Completed a basic Full-stack application deployment flow on AWS:** Learned how to combine multiple foundational services covered in previous weeks (S3, EC2, RDS, VPC) to bring a complete application comprising Frontend, Backend, and Database to the cloud environment.
- **Clearly understood how to connect across service tiers:** Grasped how to configure Security Groups following security best practices (opening only necessary ports to allow EC2 to connect to RDS) as well as how to handle configurations so the static interface on S3 can call APIs from the EC2 server.
- **Became more proactive in monitoring and operations:** Became familiar with the performance monitoring interface on Amazon CloudWatch to observe resource health, and learned how to use Elastic IP to keep a fixed access address for the Backend server.