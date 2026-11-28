---
title: "Blogs Posted"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section summarizes the technical blog posts published on [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) during the First Cloud AI Journey (FCAJ) internship, covering practical experiences in deploying, securing, and optimizing AWS architectures.

### [Blog 1 - The Journey of Deploying a System to AWS: From HTTP, Domainless HTTPS to 3 Ways of Building a Load Balancer](3.1-Blog1/)
Recounts the step-by-step evolution of a frontend + backend system on AWS: starting from a basic HTTP setup with Amazon S3 and EC2, enabling HTTPS without purchasing a custom domain using Amazon CloudFront (with Origin Access Control for S3 and path-based routing `/api/*`), and experimenting with 3 load balancing approaches (client-side round-robin, self-hosted Nginx reverse proxy on EC2, and AWS-managed load balancing).

### [Blog 2 - Hands-On FinOps on AWS: Cutting >60% of ECS Fargate & RDS Infrastructure Costs Without Sacrificing Security](3.2-Blog2/)
Analyzes common cost traps in a multi-AZ 3-tier AWS architecture (NAT Gateways, over-provisioned 24/7 compute/RDS, orphaned Public IPv4 addresses, and fixed-fee services) and presents 5 practical FinOps strategies: replacing NAT Gateways with a 3-tier Security Group shield + S3 Gateway Endpoint, load-based ECS Auto Scaling (`Min=1`, `Max=2`), RDS Single-AZ with Storage Autoscaling, Public IPv4 auditing, and maximizing AWS Free Tier / Always Free limits.

### [Blog 3 - Session Policies in Amazon EKS Pod Identity](3.3-Blog3/)
Introduces the session policies feature in Amazon EKS Pod Identity, which allows narrowing IAM permissions per pod via inline session policies (effective permissions = intersection of the IAM role and session policy). This helps enforce least privilege, avoid over-permissioning when sharing an IAM role across workloads, support same-account and cross-account access, and reduce IAM role management overhead in large clusters.
