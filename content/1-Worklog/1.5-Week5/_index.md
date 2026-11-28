---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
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

### Week 5 Objectives:

- Grasp foundational knowledge of the HTTP/HTTPS protocol and how the Application Load Balancer (ALB) works.
- Get familiar with the Serverless computing model through the AWS Lambda service.
- Gain an overview of messaging and event orchestration services including Amazon SNS, Amazon SQS, and Amazon EventBridge.
- Participate in office support activities and finalize brainstorming for the end-of-term group project.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Learn HTTP/HTTPS and Application Load Balancer (ALB):** <br>&emsp; + Review the differences between HTTP and HTTPS protocols and how SSL/TLS certificates work. <br>&emsp; + Learn Load Balancing concepts and how ALB distributes traffic across multiple EC2 instances. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html> |
| Tue | - **Learn AWS Lambda Overview:** <br>&emsp; + Get familiar with Serverless concepts and how AWS Lambda executes code based on events without managing servers. <br>&emsp; + **Hands-on:** Create a simple Lambda function on the Console and verify execution results via logs. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| Wed | - **Support Activity & Learn Amazon SNS, SQS:** <br>&emsp; + Participate in cleaning and arranging classrooms at the internship host organization (14/10). <br>&emsp; + Learn message queuing concepts with Amazon SQS and push notification (Pub/Sub) mechanisms with Amazon SNS. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> <br> <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| Thu | - **Learn Amazon EventBridge & Compare Event Models:** <br>&emsp; + Learn how Amazon EventBridge routes events across AWS services and sets up automated schedules (Cron/Schedule). <br>&emsp; + Distinguish basic use cases among SQS, SNS, and EventBridge in application architectures. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| Fri | - **Finalize Group Project Ideas (Brainstorm):** <br>&emsp; + Discuss with team members to lock in the project topic and functional scope. <br>&emsp; + Draft a list of basic AWS services expected to be applied to the system architecture. | 16/10/2026 | 16/10/2026 | |

### Week 5 Achievements:

- **Clearly understood load balancing and transport security:** Grasped the operating principles of HTTP/HTTPS as well as the role of Application Load Balancer in routing requests and increasing high availability for web applications.
- **Took initial steps into Serverless with AWS Lambda:** Understood the benefits of running code without continuously maintaining servers and built and tested a basic Lambda function hands-on.
- **Distinguished application integration services (SNS, SQS, EventBridge):** Gained a big-picture view of how system components communicate asynchronously (SQS queues, SNS notifications, and EventBridge event routing) to reduce tight coupling between services.
- **Locked in direction for the group project:** Completed the brainstorming session with the team, agreed on the real-world problem to solve, and defined the list of foundational AWS services to implement in upcoming weeks.