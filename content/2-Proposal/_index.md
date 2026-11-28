---
title: "Proposal"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Project F — Multi-Season Club Event, Budget & AI Management Platform
## AWS Cloud-Native Solution Combining Serverless Containers, Secure CDN, and Generative AI

### 1. Executive Summary
**Project F** is designed for university student clubs and academic organizations (deployed in practice for a club model of 50 - 200 members, operating 10 – 20 event seasons per year) to comprehensively digitize the event organization lifecycle across multiple terms. The platform manages end-to-end from member profiles, transparent budget estimation — expense approval with original supporting documents, version control of documents and media publications, to post-event knowledge synthesis (Post-Mortem, FAQ, Feedback) using Artificial Intelligence (**Generative AI**). The system leverages the **AWS Cloud-Native** ecosystem including **AWS WAF**, **Amazon CloudFront**, **Amazon S3**, **Amazon ECS Fargate**, **Amazon RDS for PostgreSQL**, **Amazon Cognito**, **Amazon SES**, and **Amazon Bedrock**, delivering flexible scalability, Zero-Trust security, and superior operating cost optimization.

### 2. Problem Statement
*Current Problem*  
Event organization activities at student clubs currently rely on Excel spreadsheets, personal Google Drives, and fragmented chat groups. Whenever leadership transfers to a new Executive Board term, planning data, incident handling scripts, and attendee feedback are lost. The budget estimation — actual expense reconciliation process lacks direct linkage to original receipt photos; meanwhile, hundreds of open-ended survey forms after each event take hours of manual synthesis.

*Solution*  
**Project F** builds a unified platform on AWS: the **React** interface is privately hosted on **Amazon S3** via **Origin Access Control (OAC)** and globally distributed by **Amazon CloudFront** with an **AWS WAF** firewall layer. The **Spring Boot 3 (Java 21)** business processing tier is packaged as a container on **Amazon ECR** and operated serverlessly on **Amazon ECS Fargate**, with access routed by an **Application Load Balancer (ALB)** featuring **Application Auto Scaling across 2 AZs**. Identity and financial data are stored on **Amazon RDS for PostgreSQL 18** placed in a Private Subnet, while all large receipt/publication files are uploaded by the browser directly to **Amazon S3** via **Pre-signed URL**. The system authenticates users with **Amazon Cognito**, sends notifications via **Amazon SES**, and applies **Amazon Bedrock (`ap-southeast-2` Sydney)** to automatically analyze event survey reports, suggest FAQs, assist in incident analysis, and operate a multi-season lookup RAG Chatbot.

*Benefits and Return on Investment (ROI)*  
The solution standardizes workflows for 4 specialized departments (`HR`, `PLAN`, `MEDIA`, `ACADEMIC`), shortens **new season budget planning time** thanks to the automatic data inheritance mechanism from the previous season (`SQL Views`), and reduces **post-event survey reading and comprehension time** thanks to AI report synthesis. Infrastructure cost on the AWS Pricing Calculator for all 11 billable items reaches **77.74 USD/month** (889.08 USD/12 months) at standard On-Demand pricing, decreasing **down to only 37.11 USD/month** when applying **AWS Free Tier** policies (and **0.00 USD/month** in actual out-of-pocket cost during the initial deployment phase thanks to the 200 USD AWS Promotional Credit package). No physical hardware procurement or third-party software licensing costs are incurred.

### 3. Solution Architecture
To thoroughly resolve fragmented data across terms, bottlenecks in processing large-capacity receipt/publication files, and heavy manual survey synthesis workloads within the minimal budget of a student club, **Project F** applies an **AWS Cloud-Native** architecture clearly separating 4 functional layers: edge UI delivery (**CloudFront + S3**), offloading heavy file uploads directly to storage (**S3 Pre-signed URL**), elastic business processing during peak seasons (**ECS Fargate Auto Scaling + Amazon RDS**), and on-demand automated information synthesis (**Amazon Bedrock** cross-region in Sydney). The entire system operates across 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`) in the Singapore Region (`ap-southeast-1`) and has automated releases via **GitHub Actions + AWS IAM OIDC**:

![Project F AWS Cloud Architecture](/fcj-workshop-NguyenHuyPhong/images/2-Proposal/project-f-architecture.png)

*(Original AWS Icons architecture diagram: [project-f-architecture.xml](/fcj-workshop-NguyenHuyPhong/images/2-Proposal/project-f-architecture.xml) | Live deployment: [https://d1tfb39o1ucbfq.cloudfront.net](https://d1tfb39o1ucbfq.cloudfront.net))*

*AWS Services Used*  
- *AWS WAF*: Protects the edge layer in front of CloudFront (Rate-based rule 2,000 req/5 min/IP + 4 AWS Managed Rule Groups against SQLi, XSS, Botnet).  
- *Amazon CloudFront & CloudFront Functions*: Unified distribution of both the SPA interface (`/*`) and REST API (`/api/*`) under a single HTTPS domain; uses the edge function `project-f-spa-rewrite` for React Router navigation without using Custom Error Page overriding API `403`/`404` JSON error codes.  
- *Amazon S3*: Consists of 2 buckets with Public Access locked down — `project-f-fcode-web` (contains SPA build accessed via CloudFront OAC) and `project-f-fcode` (stores receipts, documents, publications via Pre-signed URL with S3 Lifecycle transitioning to Standard-IA / Glacier).  
- *Amazon VPC & S3 Gateway Endpoint*: Virtual network `projectf-vpc` (`10.0.0.0/16`) partitioned into 2 Public Subnets and 1 Private Subnets along with `projectf-vpce-s3` routing internal S3 traffic for free, eliminating NAT Gateway costs.  
- *Application Load Balancer (ALB)*: Layer 7 load balancer (`project-f-alb`) routing to Target Group `project-f-backend-ecs` (`HTTP:8080`, Health Check `/api/swagger-ui/index.html`), locking Security Group to only accept connections from CloudFront's Prefix List (`pl-31a34658`).  
- *Amazon ECS on AWS Fargate & Application Auto Scaling*: Runs Spring Boot / Java 21 containers (`0.25 vCPU`, `1 GB RAM`), locks Security Group to only accept port `8080` from ALB, automatically scales from 1 to 2 tasks across 2 AZs when CPU > 70% or RAM > 80%.  
- *Amazon ECR*: Stores private Docker images (`project-f-backend`, multi-stage `eclipse-temurin:21-jre-alpine`) with a Lifecycle Policy automatically cleaning up old builds.  
- *Amazon RDS for PostgreSQL 18*: Managed relational database (`db.t4g.micro`, KMS Encrypted) completely isolated in a Private Subnet, opening only port `5432` to the ECS Fargate Security Group.  
- *Amazon Cognito (User Pool)*: Manages identity, JWT authentication (RS256 via JWKS), and club member account provisioning following the **Backend-driven Auth** model (Frontend stores no Cognito keys).  
- *Amazon SES*: Sends transactional emails (new account provisioning, password reset) via AWS SDK (`SesV2Client`) verifying custom domain `@sealfpthackathon.io.vn` (Production Access), requiring no static SMTP password.  
- *Amazon Bedrock*: Provides AI inference models (fast tier & deep analysis tier via Cross-Region Inference Profile in Sydney) for the multi-season knowledge Chatbot, income/expense receipt scanning, survey report synthesis, FAQ suggestions, and incident analysis.  
- *AWS IAM, SSM Parameter Store, CloudWatch, SNS, CloudTrail & AWS Budgets*: Separates `ecsTaskExecutionRole` (pulling ECR images, injecting `SecureString` from SSM, writing logs) and `project-f-ecs-task-role` (calling S3, Cognito, SES, Bedrock without static keys); monitors logs/metrics, alerts via SNS, audits via CloudTrail, and controls budgets with AWS Budgets.  

*Component Design*  
- *Frontend & Edge CDN Tier*: React 19 + TypeScript + Vite application calls RESTful JSON via `/api/v1/*` on the same CloudFront HTTPS domain, eliminating Mixed Content errors and preserving standard error responses from Backend.  
- *Authentication & Account Provisioning Tier (Backend-driven Auth)*: All login, session refresh, and OTP password reset operations go through `/api/v1/auth/*` on Spring Boot to Amazon Cognito; when the Executive Board adds or Excel-imports members, Backend automatically creates users on Cognito, sends HTML/Text emails via Amazon SES, and only links `auth_user_id` into the `club_members` table after successful email delivery.  
- *Distributed File Processing Tier*: The `S3Presigner` module grants direct upload/download permissions with S3 for 10 minutes (limited to $\le 15\text{ MB}$ for receipts, $\le 50\text{ MB}$ for documents), offloading 100% of heavy file bandwidth from ALB and Fargate containers.  
- *Business Logic & Database Tier*: Organized following *Package-by-Feature (Vertical Slice)* architecture on Spring Boot 3.3.4, leveraging PostgreSQL advanced data types (`UUID`, `ENUM`, `JSONB`), Read-only SQL Views for real-time budget reconciliation, and security functions `projectf_private.*` for account linking.  
- *Artificial Intelligence Tier (`AiModelRouter` & `LlmGateway`)*: Automatically classifies request complexity to select cost-saving models, caches reports using the *Snapshot Watermark* technique on PostgreSQL, and automatically fails over (*Multi-Provider Fallback*) to **Google Gemini API** and the internal `LocalHeuristicAiEngine` analyzer if Bedrock is disrupted.  

### 4. Technical Implementation
*Implementation Phases*  
The project is executed by a 3-member team following a dual ownership model (*Dual-Axis Ownership*: each member is in charge of 1 application Vertical Slice and 1 AWS infrastructure Pillar) across 4 phases:  
1. *Business Analysis, DB Normalization & Architecture Design*: Build system specifications, PostgreSQL schemas, multi-AZ VPC network diagrams on Draw.io, and prepare cost estimates using AWS Pricing Calculator (Weeks 3 – 4).  
2. *Provisioning Foundational Infrastructure & Shared Services*: Set up VPC, Subnets, S3 Gateway Endpoint, Private Subnet RDS, Cognito JWT, SES, and the S3 Pre-signed URL module (Weeks 5 – 6).  
3. *Developing 3 Full-Stack Subsystems & GenAI Integration*: Complete Event/HR management, Budget/Expense Approval, Document/Knowledge Repository, and the AI router on Amazon Bedrock Sydney (Weeks 7 – 8).  
4. *Containerization, Edge Security, CI/CD Automation & FinOps Optimization*: Deploy ECR, ALB, ECS Fargate Auto Scaling, CloudFront OAC + WAF, GitHub Actions OIDC, CloudWatch Alarms + SNS, CloudTrail, and cost optimization auditing (Weeks 9 – 11).  

*Technical Requirements*  
- *Application Development*: Java 21, Spring Boot 3.3.4, Spring Security OAuth2 Resource Server, AWS SDK for Java (`s3`, `cognitoidentityprovider`, `ses`, `bedrockruntime`), React, TypeScript, Vite.  
- *Cloud Operations & DevSecOps*: Docker (`linux`), GitHub Actions OIDC (`AssumeRoleWithWebIdentity`), AWS CLI, 3-layer chained Security Groups (`pl-31a34658 -> alb-sg -> projectf-ecs-sg -> rds-sg`), and no static secret keys stored in source code.  

### 5. Roadmap & Milestones
- *Weeks 3 – 4 (Initiation & Design)*: Complete technical specifications, ERD schemas, AWS architecture drawings, and budget estimation tables.  
- *Weeks 4 – 6 (Core Infrastructure)*: Operate multi-AZ VPC networking, RDS PostgreSQL 18, Amazon Cognito login, and S3 Pre-signed URL upload flows.  
- *Weeks 7 – 8 (Business Logic & AI)*: Launch all 3 Vertical Slices, send emails via Amazon SES v2, and integrate 4 AI features on Amazon Bedrock.  
- *Weeks 9 – 10 (Production & CI/CD)*: Bring the system onto ECS Fargate + CloudFront + AWS WAF and automate the GitHub Actions OIDC pipeline.  
- *Week 11 (Monitoring, FinOps & Acceptance)*: Enable multi-AZ Auto Scaling, CloudWatch + SNS alerts, CloudTrail auditing, load testing, and finalize bilingual report/workshop packages.  

### 6. Budget Estimation
View the detailed public estimate on [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=75880d1b64a6228dfacdbb4d2aae89d31dc4f24f)  
Or download the [budget estimation data file (JSON)](/fcj-workshop-NguyenHuyPhong/images/2-Proposal/aws-pricing-calculator-estimate.json).

*Infrastructure Costs (Per AWS Pricing Calculator in `ap-southeast-1` & `ap-southeast-2` with AWS Free Tier Deductions)*  
- *AWS Fargate*: **13.27 USD/month** (Linux/x86, 1 baseline task `0.25 vCPU`, `1 GB RAM`, 730 hours/month, 20 GB free ephemeral storage).  
- *Application Load Balancer*: 18.63 USD/month On-Demand → **0.00 USD/month in the first 12 months** (750 ALB hours + 15 LCUs free under AWS Free Tier).  
- *Amazon RDS for PostgreSQL*: 21.01 USD/month On-Demand (`db.t4g.micro` Single-AZ, 20 GB `gp2` SSD) → **0.00 USD/month in the first 12 months** (750 hours of `db.t4g.micro` + 20 GB SSD + 20 GB Backup free).  
- *Amazon S3 Standard*: 0.57 USD/month On-Demand (20 GB storage, 10,000 PUT/POST/LIST, 50,000 GET) → **0.43 USD/month in the first 12 months** (first 5 GB + 2,000 PUT + 20,000 GET free).  
- *Data Transfer*: 0.60 USD/month On-Demand (5 GB inbound, 5 GB outbound to Internet) → **0.00 USD/month** (100 GB/month Data Transfer Out permanently free).  
- *Amazon CloudFront*: **0.06 USD/month** (1 GB POST/PUT JSON to Origin; 20 GB outbound to Internet & 200,000 HTTPS requests permanently free in the 1 TB & 10M requests Always Free tier).  
- *AWS WAF (`project-f-waf`)*: **10.12 USD/month** (1 Web ACL, 1 Custom Rate-limit Rule, 4 AWS Managed Rule Groups, 0.2 million requests).  
- *Amazon Simple Email Service (SES)*: 0.20 USD/month On-Demand (2,000 outbound emails/month) → **0.00 USD/month in the first 12 months** (3,000 emails/month free).  
- *Amazon Bedrock — Anthropic Claude Haiku 4.5 (`ap-southeast-2` Sydney)*: **2.28 USD/month** (On-Demand Standard, ~1,825 AI calls/month averaging 400 input tokens & 150 output tokens/request).  
- *Amazon Elastic Container Registry (ECR)*: 0.05 USD/month On-Demand (0.5 GB private repo, 0 GB data transfer) → **0.00 USD/month** (first 500 MB free).  
- *Public IPv4 Address (Amazon VPC)*: **7.30 USD/month** (2 active Public IPv4 addresses running 730 hours/month × 0.005 USD/hour).  
- *Always Free Services (0.00 USD/month)*: Amazon Cognito (`< 10,000 MAU`), S3 Gateway VPC Endpoint (`projectf-vpce-s3`), SSM Parameter Store Standard, CloudWatch (`< 5 GB` logs retained 7 days & 3 Alarms), Amazon SNS (`< 1,000` email notifications), AWS CloudTrail (1 Management Trail), and AWS IAM OIDC.  

*Total*:  
- **At standard On-Demand rates (11 services on Pricing Calculator)**: **77.74 USD/month** (**932.88 USD/12 months**).  
- **After applying AWS Free Tier policy (-40.63 USD/month deduction)**: **37.11 USD/month** *(and **0.00 USD/month** actual cash paid during the project period thanks to deduction from the 200 USD AWS Promotional Credit fund)*.  

*Cost Optimization Strategies*  
- *Maximize AWS Free Tier*: Eliminates 40.63 USD/month in RDS, ALB, CDN, Auth, and monitoring tool costs.  
- *Pay-per-use Serverless Architecture*: Uses ECS Fargate Auto Scaling (`Min = 1, Max = 2`), S3 + CloudFront instead of separate web servers, and Bedrock model tiering (`Haiku` vs. `Sonnet v2`) with Snapshot Cache on PostgreSQL (reducing repeated token calls by >85%).  
- *Set Up Data Lifecycle Policies*: Enables S3 Lifecycle to automatically move old season documents to `Standard-IA` (after 30 days) and `Glacier` (after 90 days); sets 1-day ECR Lifecycle and 7-day CloudWatch Logs retention.  
- *Select Appropriate Compute Tiers & Optimize Networking*: Offloads heavy files via S3 Pre-signed URL to run smoothly on `0.25 vCPU / 1 GB RAM`, uses Graviton chip `db.t4g.micro`, and replaces NAT Gateway (32.85 USD/month) with Security Groups locked to CloudFront Prefix Lists combined with a free S3 Gateway Endpoint.  

### 7. Risk Assessment
*Risk Matrix*  
- *Cost spikes due to request spam or redundant resources*: High impact, medium probability.  
- *Regional AI service disruption or hitting Bedrock rate limits*: Medium impact, medium probability.  
- *Network attacks bypassing CDN/WAF or exposed configuration keys*: High impact, low probability.  
- *Faulty new container release causing API downtime*: High impact, low probability.  

*Mitigation Strategies*  
- *Cost Control*: Block early with WAF Rate-based Rule (2,000 req/5m/IP), apply automated S3/ECR/Logs Lifecycle policies, and set up **AWS Budgets (`ProjectF-Monthly-Cap`)** alerts.  
- *AI Reliability*: Integrate retry mechanisms and automatic failover (*Multi-Provider Fallback*) from Amazon Bedrock to Google Gemini API and the internal `LocalHeuristicAiEngine` analyzer.  
- *Defense-in-Depth Security*: Lock `alb-sg` to only accept CloudFront's Prefix List, close all direct Internet access to Fargate & RDS Private Subnets, use IAM OIDC and SSM `SecureString`.  

*Contingency Plan*  
- Enable automatic **ECS Deployment Circuit Breaker with Auto-Rollback** to revert to the previous stable container version if Health Check `/api/v3/api-docs` fails.  
- Maintain automated backups on Amazon RDS

### 8. Expected Outcomes
*Technical Improvements*: Completely replaces fragmented management processes with a standard Cloud-Native system featuring flexible multi-AZ load handling, high-speed direct large file uploads to S3, and automated information synthesis using Generative AI.  
*Long-Term Value*: Forms a repository of financial data and organizational experience accumulated across multiple generations of club students, while providing a model reference architecture on AWS that can be replicated for networks of other clubs and academic organizations.