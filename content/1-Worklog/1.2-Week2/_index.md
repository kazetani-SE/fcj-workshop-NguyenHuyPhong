---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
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

### Week 2 Objectives:

- Understand basic networking architecture on AWS through Amazon VPC (Subnet, Internet Gateway, Route Table).
- Learn how to launch EC2 virtual servers in Public and Private network environments, along with protective firewall layers such as Security Group and Network ACL.
- Explore how to securely access EC2 instances located in an internal network (Private Subnet) via AWS Systems Manager (SSM) and VPC Endpoint without opening public SSH ports or going through a Bastion Host.
- Get familiar with basic hybrid network connectivity models via Site-to-Site VPN.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Set Up Basic Network Infrastructure (Amazon VPC):** <br>&emsp; + Learn VPC concepts, IP address ranges (CIDR), and subnetting. <br>&emsp; + Create a new VPC with 2 Public Subnets and 2 Private Subnets across different Availability Zones. <br>&emsp; + Create an Internet Gateway (IGW) and configure the Route Table to route outbound Internet traffic for Public Subnets. | 21/09/2026 | 21/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://www.youtube.com/watch?si=KN6VExYjvDvSNst9&v=fVhBPuI54o8&feature=youtu.be> |
| Tue | - **Launch EC2 Instances and Configure Network Security:** <br>&emsp; + Create 2 EC2 instances: 1 instance placed in a Public Subnet and 1 instance placed in a Private Subnet. <br>&emsp; + Understand the differences between Security Group (Stateful) and Network ACL (Stateless). <br>&emsp; + Create and attach appropriate Security Groups and NACLs to each corresponding EC2 instance and Subnet. | 22/09/2026 | 22/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-tutorials-intro.html> <br> 3. <https://www.youtube.com/watch?si=KN6VExYjvDvSNst9&v=fVhBPuI54o8&feature=youtu.be> |
| Wed | - **Configure IAM Role for AWS Systems Manager (SSM):** <br>&emsp; + Learn how to manage and access EC2 instances without using an SSH Key or opening port 22. <br>&emsp; + Create an IAM Role with the `AmazonSSMManagedInstanceCore` policy and attach it to both created EC2 instances to allow SSM connections. | 23/09/2026 | 24/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-tutorials-intro.html> <br> 3. <https://www.youtube.com/watch?si=KN6VExYjvDvSNst9&v=fVhBPuI54o8&feature=youtu.be> |
| Thu | - **Deploy VPC Endpoints to Connect to Private EC2:** <br>&emsp; + Understand how Interface VPC Endpoints (AWS PrivateLink) work. <br>&emsp; + Create the required VPC Endpoints for SSM (`ssm`, `ssmmessages`, `ec2messages`) inside the VPC. <br>&emsp; + Practice connecting directly to the Private EC2 instance via Session Manager without routing through the Public EC2 instance or using a NAT Gateway. | 25/09/2026 | 28/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> <br> 2. <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-tutorials-intro.html> |
| Fri | - **Explore and Configure Site-to-Site VPN Connections:** <br>&emsp; + Gain an overview of network connection architecture between On-premises infrastructure and an AWS VPC via Site-to-Site VPN. <br>&emsp; + Practice configuring basic components such as Customer Gateway, Virtual Private Gateway, and establishing VPN connection tunnels. | 25/09/2026 | 25/09/2026 | 1. <https://000003.awsstudygroup.com/1-introduce/> |

### Week 2 Achievements:

- **Understood and built basic VPC network infrastructure hands-on:** Mastered how to divide Public Subnets and Private Subnets, and understood packet routing through Internet Gateways and Route Tables.
- **Deployed and protected EC2 instances across multiple layers:** Learned how to launch EC2 instances in different network zones and clearly distinguished between Security Groups (filtering at the instance level) and Network ACLs (filtering at the subnet level) to control inbound/outbound traffic flows.
- **Mastered a secure method to access Private EC2 instances:** Instead of setting up a Bastion Host in a Public Subnet or opening SSH ports that pose security risks, learned how to combine IAM Roles, AWS Systems Manager (Session Manager), and VPC Endpoints to access internal servers directly over AWS's private network.
- **Gained an overview of Hybrid network connectivity:** Understood how to set up encrypted Site-to-Site VPN tunnels to connect external internal networks with the AWS cloud environment.