---
title: "Event 2 - AWS Cloud Day and AI"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Recap: AWS Cloud Day and AI

**AWS Cloud Day and AI** is a large-scale event connecting Cloud architectural design mindsets, data platform modernization, and the application of **Agentic AI** to real-world enterprise challenges. The content below synthesizes technical perspectives from the Keynote session alongside in-depth breakout discussions centered on building reliable, well-governed AI systems that deliver clear operational impact.

---

### 1. General Information

| Item | Details |
| :--- | :--- |
| **Event Name** | AWS Cloud Day and AI |
| **Date** | Tuesday, 29/09/2026 |
| **Time** | 09:00 – 17:00 (UTC+7) |
| **Location** | 26th Floor, Bitexco Financial Tower, Ho Chi Minh City |
| **Role** | Attendee |

---

### 2. Personal Objectives for Attending

- Understand the close relationship between the actual characteristics of each workload, system architecture mindsets, and fault tolerance during operations.
- Observe how modern data platforms, AI Agent architectures, and AI-assisted software development lifecycles (AI-native SDLC) integrate across the entire application lifecycle.
- Draw lessons from real-world enterprise deployments regarding reliability, security, cost optimization, and the accountability of engineers.

---

### 3. Featured Speakers

The program brought together a special Keynote session and 39 specialized technical talks from AWS experts and major technology and financial enterprises:

| Organization / Group | Speakers and Roles |
| :--- | :--- |
| **Amazon / Keynote** | **Dr. Werner Vogels** – Chief Technology Officer and Vice President, Amazon (Keynote) |
| **AWS – Solutions Architects** | Phuc Nguyen, Diep Nguyen Hoang, Dzung Ha, Khoi Phan, Quan Phuong, Trung Nguyen, Thanh Dang, Taiki Dang, Hien |
| **AWS – Senior / Specialist Solutions Architects** | Thi Nguyen, Lai Trung Hieu, Huy Tran (Senior Solutions Architect); Trung Tri Nguyen (Analytics Specialist Solutions Architect); Toan Huynh (Specialist Solutions Architect) |
| **AWS – Customer / Account Management** | Hung Hoang, Linh Pham (Senior Customer Solutions Manager); Luu Thuy Linh (Account Manager); Tan Huynh, Trung Nguyen (Technical Account Manager) |
| **AWS Professional Services** | Thanh Nguyen – Senior Delivery Consultant |
| **VPBank** | Thai Hong Pham – Head of Enterprise Data Architect; Yen Trinh – Application Platform Engineer |
| **Techcom Securities (TCBS)** | Doan The Long – Senior Manager, Software Engineering |
| **Vietnam International Bank (VIB)** | Tuan Le – Head of AI Center; Hoang Nguyen – AWS Cloud Engineer |
| **TechX Corporation** | Ngo Manh Ha – CEO |
| **Techcom Life** | Pham Tan Anh Khoa – Head of Technology Governance & Delivery; Vu Quang Tam – Project Manager, AI Initiatives |
| **G-AsiaPacific Vietnam** | Vo Xuan Minh Tuan – Senior Solutions Architect; Pham Thi Hong Hanh – Cloud Consultant |
| **FCAJ** | Phuong Nguyen Huu – Cloud Engineering; Bui Huy Hoang – Data Engineer |
| **VinUni** | Nguyen Duc Manh – AI Researcher |
| **Canon Vietnam** | Dinh Ngoc Hieu – System Administrator |
| **SoftwareOne Vietnam** | Nguyen Huu Toan – Solution Architect |
| **eCloudvalley** | Vu Gia Khanh – Solution Architect Lead |
| **Cloud Kinetics** | Dung Luong Tien – Cloud Engineer |
| **Katalon** | Vu Bui – Technical Director |
| **NTQ Solution** | Pham Minh Quang – DevOps Engineer |
| **Renova Cloud** | Nguyen Thai Binh – Head of DevOps |
| **Datadog** | Bang Truong – Sales Engineer |
| **Vingroup** | Kha Van – Cloud Infrastructure Security Specialist |
| **GoTymeX** | Nguyen Trung Truc – Senior Platform Engineer; Huynh Van Toan – Platform Lead |

---

### 4. Key Program Highlights

#### 4.1. Keynote: Systems Thinking and the "Renaissance Developer" Archetype (Dr. Werner Vogels)
- **Choosing architecture driven by real usage behavior:** Through the story of a large-scale database outage at Amazon, the talk highlighted the limits of forcing a single technology to serve every access pattern. Simple key-value lookups and complex relational transaction processing are fundamentally different in nature — this exact analysis gave birth to the design philosophy behind Dynamo. Consequently, selecting a data store must be based on query access patterns, consistency requirements, scale, and how the system behaves under failure.
- **Designing and measuring under the assumption that failures always happen:** Average metrics often mask unusually slow requests (*Tail latency*). The **P99.9** metric (the latency threshold covering 99.9% of requests) carries a completely different meaning from availability rates. Isolating fault domains, testing failovers, preparing recovery procedures, and conducting **GameDay** drills turn fault-tolerance assumptions into proven operational capabilities.
- **Engineering capabilities beyond code generation:** The **Renaissance Developer** concept describes an engineer who combines curiosity, systems thinking, ownership, T-shaped expertise, and strong communication skills. As AI helps write code faster, engineers must still understand the business problem, articulate architectural trade-offs, verify the correctness and security of AI-generated code, and take ultimate accountability for every change pushed to production.

#### 4.2. Notable Technical Sessions
1. **AI-Ready Data Platforms and Enterprise Analytics:**
  - A case study from **VPBank** shared their journey of consolidating over 600 TB of data from legacy warehouses onto **Amazon Redshift**, combined with a lakehouse architecture to share data across multiple departments while maintaining strict control over replication, performance, and governance.
  - Other sessions emphasized the role of **Amazon S3**, **Apache Iceberg**, and open catalogs in ensuring data freshness, lineage, quality, and access permissions before feeding data as grounding for AI Agent reasoning.
2. **AI-Native SDLC and Independent Quality Verification:**
  - **TCBS** shared their experience applying **Kiro** and the **AI-DLC** workflow, cutting development time by 26% by embedding AI end-to-end across requirements analysis, design, testing, and documentation rather than measuring output merely by lines of code generated.
  - *Spec-driven development* helps clarify acceptance criteria right from the start; alongside this, a talk from **Katalon** stressed the necessity of independently verifying AI-generated outputs and maintaining traceable testing evidence.
3. **Agent Architectures, Frameworks, and Operational Services:**
  - Analyzed the interplay between orchestration frameworks (**Strands**, **LangGraph**) and managed runtime services (**Bedrock AgentCore**) to handle ReAct loops, state management, memory, observability, and tool invocation via the **MCP** protocol. Adding more agents or tools always introduces trade-offs in latency and orchestration complexity.
  - Applying MCP and Knowledge Servers directly over a codebase supplies AWS guidance documentation and dependency graphs to coding assistants, helping evaluate blast radius before modifying code.
4. **GitOps, Platform Engineering, and Infrastructure Modernization:**
  - The **Vinamilk** case combined AI-assisted infrastructure operations with GitOps workflows on **EKS** and **Argo CD**, paired with temporary privilege elevation and human approval gates; IaC sessions emphasized reviewing Terraform/OpenTofu code via Pull Requests and handling *configuration drift*.
  - A migration roadmap moving a NestJS/Angular system from EC2/PM2 to EKS with **FluxCD** demonstrated the benefits of using Git as the single source of truth for configuration and fast rollbacks via `git revert`. An Internal Developer Platform (IDP) model combining **Backstage, Crossplane, and Terragrunt** standardizes multi-account infrastructure provisioning. Additionally, **EKS Hybrid Nodes** and **AWS Transform** support phased containerization and modernization of SQL Server/.NET systems.
5. **Security, Workload Identity, and Controlled Autonomy:**
  - Highlighted eliminating static access keys through workload identities via **IAM** and **STS** (short-lived sessions) and enforcing the *Least Privilege* principle.
  - Applied *Defense in depth*: an AI Agent's permission scope is only expanded based on verifiable evidence, clear business authority, and human approval mechanisms. Sessions on Landing Zones for DevOps Agents and **AWS Security Agent** covered governing infrastructure read access, compliance, and on-demand automated security testing.
6. **Cost Control and Observability for GenAI:**
  - Sessions on **Amazon Bedrock** cost governance and *model routing* pinpointed cost-inflation drivers such as overly long prompts, repetitive agent loops, or using oversized models for simple tasks; they recommended pairing monitoring with threshold limits and near-real-time *kill switch* mechanisms.
  - Beyond the four classic monitoring signals (*latency, errors, traffic, saturation*), GenAI systems must also track cost, safety, and response quality. Similarly, the **S3 Storage Tiering** session noted that choosing cheaper storage classes must be balanced against access frequency and retrieval speed.
7. **Evidence-Based Business Applications and Operations:**
  - **Techcom Life** shared a cloud-native insurance architecture; sessions on **Amazon Quick Suite** and Enterprise Knowledge Hubs illustrated how to connect fragmented data sources into controlled action workflows.
  - Fraud detection workloads combined **Iceberg/Athena**, the **Amazon Neptune** graph database, **XGBoost**, and **GraphRAG** to trace anomalous relationship networks; in manufacturing, data from SCADA, Historian, and MES was unified into an Industrial Data Fabric.
  - Incident investigation workflows at **GoTymeX** applied **AWS DevOps Agent** to correlate APM traces, **Datadog** metrics, and infrastructure signals; **TechX**'s Xora solution linked incident context to human-controlled remediation workflows with post-action verification.

---

### 5. Personal Takeaways

Attending a full-day event packed with perspectives from both global technical leaders and engineering teams operating large-scale systems in Vietnam significantly reshaped how I approach learning and building Cloud projects:

1. **Start with the Problem and Data Characteristics, Not by Chasing Technology:**
  - When working on student projects, I used to pick a familiar tech stack upfront (for example, dumping all data into a single relational database, or always calling the largest AI model) and force the problem to fit it. Dr. Werner Vogels's Keynote made me realize I need to work backward: thoroughly analyze query patterns, read/write frequencies, latency requirements (especially tail latency at P99), and costs before locking in a storage service or AI model.

2. **Code Working Locally Is Not Production Readiness:**
- Previously, I gauged project progress mainly by whether a feature worked or not. Through the sessions on GitOps, Observability, and GameDay, I understood that a system is only truly complete when it has clear log/metric monitoring, well-understood failure modes if a component goes down, a fast rollback mechanism (such as via Git revert), and tight operational cost controls.

3. **Retain Ownership When Using AI Coding Assistants:**
- AI coding assistant tools help me write code, draft Terraform configurations, and generate tests much faster, yet the talks from TCBS, Katalon, and the *Renaissance Developer* message reminded me never to become overly reliant on them. I still must read and understand every line of configuration, carefully inspect IAM/Security Group permission gaps, and write independent verification tests, because the developer remains ultimately accountable for the final quality of the system.

4. **AI Agent Autonomy Must Always Be Bounded by Human Controls:**
- Whether in automated operations workflows (DevOps Agent) or business assistance, AI should only serve to synthesize context, analyze root causes, and propose options. Every action touching real data or production infrastructure must pass through short-lived identity authentication layers (STS/IAM Least Privilege) and include a human confirmation step.

---

### 6. References

- [AWS Well-Architected Framework – Operational Excellence & Reliability Pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Documentation – Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
- [AWS Documentation – Amazon Redshift & Data Lakehouse Architecture](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html)
- [AWS Documentation – Security Best Practices in IAM (Temporary Credentials & Least Privilege)](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Architecture Blog – Cost Optimization & Model Routing Strategies on Amazon Bedrock](https://aws.amazon.com/blogs/architecture/)

![Event 2 Participation Photo](/fcj-workshop-NguyenHuyPhong/images/4-event/event2.jpg)