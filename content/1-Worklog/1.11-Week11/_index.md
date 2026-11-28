---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Explore extended API, serverless workflow orchestration, and distributed tracing services (**Amazon API Gateway**, **AWS Step Functions**, **AWS X-Ray**).
- Get familiar with the Container ecosystem on AWS (**Amazon ECR**, **Amazon ECS**, **AWS Fargate**, overview of **Amazon EKS**).
- Attend an AWS community tech session and start preparing technical documentation for the team's project acceptance.

### Tasks to Implement This Week:

<style>
table { width: 100%; table-layout: fixed; border-collapse: collapse; }
th:nth-child(1), td:nth-child(1) { width: 7%; }
th:nth-child(2), td:nth-child(2) { width: 53%; }
th:nth-child(3), td:nth-child(3) { width: 12%; }
th:nth-child(4), td:nth-child(4) { width: 12%; }
th:nth-child(5), td:nth-child(5) { width: 16%; word-break: break-all; }
</style>

| Day | Task | Start Date | End Date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - **Explore Amazon API Gateway:** <br>  + Differentiate REST API and HTTP API, how to configure Stage, Throttling, CORS, and authentication integrations (IAM, Lambda Authorizer, Cognito) <br>  + **Hands-on:** Create a test HTTP API connected to AWS Lambda | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html |
| Tue | - **Explore AWS Step Functions & AWS X-Ray:** <br>  + Grasp State Machine concepts, differentiate Standard and Express Workflows to coordinate multi-step Serverless processing <br>  + Explore AWS X-Ray distributed tracing mechanisms to monitor latency across each service | 24/11/2026 | 24/11/2026 | https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html <br> https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html |
| Wed | - **Attend AWS themed event:** <br>  + Join a tech talk / community meetup sharing about modern Cloud architectures and hands-on deployment experience on AWS <br>  + Take notes on practical takeaways and network with community members | 25/11/2026 | 25/11/2026 | https://aws.amazon.com/events/ |
| Thu | - **Explore Container services (ECR, ECS, Fargate, EKS):** <br>  + Learn how to store Docker images on Amazon ECR, serverless container execution mechanisms with ECS Fargate, and an overview of Kubernetes on Amazon EKS | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html <br> https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html |
| Fri | - **Review & write team project documentation:** <br>  + Compile architecture diagrams, list of used services, and setup/operation guides for the team project <br>  + Clean up unused test resources to control costs | 27/11/2026 | 27/11/2026 | https://docs.aws.amazon.com/ |

### Achieved Outcomes for Week 11:

- Clearly understand how to extend Serverless architectures by combining **API Gateway**, **Step Functions**, and **AWS X-Ray** to manage API flows and centralize error tracing.
- Grasp an overview of Container services on AWS (**ECR**, **ECS Fargate**, **EKS**) and criteria for choosing between running on EC2, ECS Fargate, or EKS.
- Gain additional practical perspectives through the themed event and complete the architecture description documentation for the team project.