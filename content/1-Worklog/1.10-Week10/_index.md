---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Finalize the **Blog post on Load Balancing & Nginx** from last week's hands-on lab results.
- Research cost optimization for AWS infrastructure (**FinOps**) in depth and complete the **second Blog post** on this topic.
- Complete feature development, bug fixes, and end-to-end testing for the group project.

### Tasks to be carried out this week:

<style>
table { width: 100%; table-layout: fixed; border-collapse: collapse; }
th:nth-child(1), td:nth-child(1) { width: 7%; }
th:nth-child(2), td:nth-child(2) { width: 53%; }
th:nth-child(3), td:nth-child(3) { width: 12%; }
th:nth-child(4), td:nth-child(4) { width: 12%; }
th:nth-child(5), td:nth-child(5) { width: 16%; word-break: break-all; }
</style>

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Write Blog Post (Load Balancing & Nginx):** <br>&emsp; + Consolidate theory, flow diagrams, and lab result screenshots from Week 9 <br>&emsp; + Finalize detailed content for the Blog post on load balancing methods and Nginx configuration | 16/11/2026 | 16/11/2026 | https://nginx.org/en/docs/http/load_balancing.html |
| Tue | - **Group Project Development:** <br>&emsp; + Perform a final review and patch security and network configuration vulnerabilities when deploying the application to AWS <br>&emsp; + Continue completing remaining UI and API components | 17/11/2026 | 17/11/2026 | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html |
| Wed | - **Research Blog Content (FinOps on AWS):** <br>&emsp; + Analyze common cost traps (keeping 2 NAT Gateways, over-provisioning ECS Fargate & RDS Multi-AZ, orphaned Public IPv4 addresses) <br>&emsp; + Research alternatives to NAT Gateway using 3-tier Security Groups + S3 Gateway VPC Endpoint, optimizing ECS Auto Scaling, and using RDS Single-AZ | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html <br> https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html |
| Thu | - **Write Blog Post (FinOps on AWS):** <br>&emsp; + Research how to audit Public IPv4 using VPC IPAM and leverage free tiers (SSM Parameter Store, CloudWatch Retention, ECR Lifecycle Policy) <br>&emsp; + Compile before/after cost comparison figures and write the complete Blog post on FinOps on AWS | 19/11/2026 | 19/11/2026 | https://docs.aws.amazon.com/vpc/latest/ipam/public-ip-insights.html <br> https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html |
| Fri | - **Finalize Group Project:** <br>&emsp; + Complete all features, run End-to-End tests, and package technical documentation for the group project | 20/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/ |

### Week 10 Achievements:

- **Completed Blog post on Load Balancing & Nginx:** Systematized load balancing theory and hands-on lab results into a complete article.
- **Completed Blog post on FinOps on AWS:** Finished the draft article sharing ways to optimize infrastructure operating costs (replacing NAT Gateway with 3-tier Security Groups + S3 Gateway Endpoint, optimizing ECS Auto Scaling, RDS Single-AZ, cleaning up excess Public IPv4 addresses, and leveraging free tiers).
- **Completed group project:** Resolved deployment security issues, finished end-to-end testing of all business flows, and got ready for the reporting phase.