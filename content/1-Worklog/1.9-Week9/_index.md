---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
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

### Week 9 Objectives:

- Learn theory and practice load balancing methods combined with Nginx to prepare content for the Workshop.
- Push to complete group project features, and review and patch vulnerabilities arising during deployment.
- Finalize visuals, diagrams, and edit the final draft for Blog post 1.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Learn Load Balancing Methods:** <br>&emsp; + Study how Load Balancers work on AWS (ALB, NLB) and common distribution algorithms (Round Robin, Least Connections, IP Hash). <br>&emsp; + Compare pros and cons of each method when applied to different types of applications. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html> |
| Tue | - **Learn Nginx & Practice Load Balancing Lab:** <br>&emsp; + Learn how to configure Nginx as a Reverse Proxy and Load Balancer. <br>&emsp; + Practice lab deployments testing the learned load balancing methods on virtual servers. | 10/11/2026 | 10/11/2026 | <https://nginx.org/en/docs/http/load_balancing.html> |
| Wed | - **Code Project (Finalize & Patch Deployment Issues):** <br>&emsp; + Push to complete remaining features for the group project. <br>&emsp; + Check and patch configuration vulnerabilities (Security Groups, IAM permissions, environment variables) when deploying to AWS. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| Thu | - **Final Lab Practice & Finalize Blog 1:** <br>&emsp; + Practice the final load balancing lab to record full results and illustrative screenshots. <br>&emsp; + Finalize the Blog 1 draft. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html> |
| Fri | - **Code Project (Optimize & Test):** <br>&emsp; + Continue fixing bugs, optimizing processing flows, and testing project stability on the deployed environment. | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |

### Week 9 Achievements:

- **Mastered load balancing techniques:** Clearly understood differences among load balancing algorithms, learned how to configure Nginx as a Load Balancer, and completed hands-on labs for the Workshop.
- **Improved project security and completeness:** Promptly identified and resolved configuration vulnerabilities when moving the application to a real AWS environment, making the system run more stably.
- **Prepared Blog 1 content:** The first blog post draft was fully edited in both technical content and illustrative visuals.