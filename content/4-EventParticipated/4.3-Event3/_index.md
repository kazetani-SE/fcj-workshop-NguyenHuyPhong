---
title: "Event 3 - Cloud Mastery"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: Cloud Mastery

The **Cloud Mastery** event delved into technical architectures and best practices for bringing **AI Agent** systems into production reliably, safely, and securely. The sessions revolved around **Amazon Bedrock AgentCore**, gateway-level authorization, context engineering strategies, and controlled agent orchestration using the **Strands** framework.

---

### 1. Event Details

| Item | Details |
| :--- | :--- |
| **Event Name** | Cloud Mastery |
| **Date** | Wednesday, October 14, 2026 |
| **Time** | 09:00 – 17:00 (UTC+7) |
| **Location** | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| **Speakers** | Phuc Khang, Lam Anh, Khuong Huynh, Bao Nguyen, Khang Duong |
| **Role** | Attendee |

---

### 2. Personal Objectives

- Understand the detailed architecture of **Amazon Bedrock AgentCore** and how operational layers (runtime, gateway, memory, identity, observability) are decoupled for AI agents.
- Learn how authentication and authorization (**Authorization**) are enforced when an agent invokes APIs, AWS Lambda functions, or MCP servers through AgentCore Gateway.
- Grasp context engineering principles (**Building Context**) and how to govern agent reasoning and execution flows with **Strands**.

---

### 3. Main Content & Key Highlights

#### 3.1. Core Services in Amazon Bedrock AgentCore
The sessions broke down the foundational services required to operate enterprise-grade AI agents without building infrastructure from scratch:
- **AgentCore Runtime:** A serverless execution environment providing per-session isolation on microVMs, supporting long-running workloads (up to several hours), auto-scaling, and Agent-to-Agent (A2A) communication.
- **AgentCore Gateway:** Acts as a unified bridge that transforms existing APIs, **AWS Lambda** functions, **OpenAPI/Smithy** specs, or **MCP servers** into standardized tools for agents, while providing centralized access control and model routing/fallback.
- **AgentCore Memory:** Manages both short-term memory (in-session context) and long-term memory (persisting facts, preferences, summaries, and knowledge across sessions) without requiring developers to manage separate databases.
- **AgentCore Identity:** Handles identity management, **JWT/OAuth** authentication, and least-privilege access delegation when an agent acts on behalf of a user across AWS resources or third-party services.
- **AgentCore Observability:** Captures step-by-step traces, logs, and metrics for agent execution (reasoning latency, tool invocations, costs, and states), integrating natively with **OpenTelemetry**, **Amazon CloudWatch**, and **AWS X-Ray**.

#### 3.2. Authorization in Bedrock AgentCore Gateway
- When an agent can invoke multiple tools via MCP or REST APIs, enforcing access control at the gateway layer is critical.
- The session walked through inbound authentication (JWT/OAuth) paired with outbound authorization via **AgentCore Identity**, ensuring the agent only invokes permitted tools and accesses data scopes authorized for the active user.

#### 3.3. Building Context for Agents
- Agent output quality directly depends on how accurate and well-structured the context supplied to the model is.
- The session covered combining active session context, long-term memory from **AgentCore Memory**, and external retrieval (Knowledge Bases), while pruning unnecessary context to reduce noise, lower latency, and control token costs.

#### 3.4. Strands: Controlled Agent Orchestration
- Introduced **Strands**, a framework designed to orchestrate an agent's reasoning and tool-execution loop in a controlled manner rather than leaving decisions entirely unconstrained.
- Highlighted how to structure orchestration flows, enforce tool execution guardrails, handle exceptions, and incorporate human oversight so agent behavior remains predictable and consistent.

---

### 4. Personal Takeaways

Attending the technical deep dives at **Cloud Mastery** gave me a much clearer blueprint of what a production-ready AI Agent architecture looks like behind the scenes:

1. **Decoupling Operational Infrastructure from Agent Logic:**
   - Previously, I viewed AI agents mostly at the application-code level (writing prompts and defining tool functions). Learning about **Bedrock AgentCore** showed me that production systems require cleanly separated infrastructure layers: session-isolated execution (*Runtime*), centralized tool exposure and routing (*Gateway*), managed state persistence (*Memory*), and tracing (*Observability*)—mirroring proven microservices design principles in backend engineering.

2. **Agent Security Belongs at the Gateway & Identity Layer, Not in Prompts:**
   - A key insight from *Authorization in Bedrock AgentCore Gateway* is that prompt instructions cannot substitute for real access control. Every tool invocation must pass through a centralized gateway enforcing JWT/OAuth validation and *Least Privilege* permissions scoped to the end user.

3. **Context Must Be Engineered Selectively:**
   - Stuffing entire conversation histories or raw documents into the context window degrades latency and inflates token costs. Separating short-term session state from summarized long-term memory (*AgentCore Memory*) keeps interactions coherent without overloading the model.

4. **Balancing LLM Flexibility with Disciplined Orchestration (Strands):**
   - **Strands** demonstrated how to combine the adaptive reasoning of LLMs with deterministic guardrails written by engineers. Integrating **OpenTelemetry** and **AWS X-Ray** traces across every tool call also makes debugging multi-step agent execution as transparent as tracing a standard distributed API request.

---

### 5. References

- [AWS Documentation – Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AWS Documentation – Amazon Bedrock AgentCore Gateway & Authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [AWS Documentation – Amazon Bedrock AgentCore Memory & Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AWS Documentation – Observability for AgentCore with CloudWatch & AWS X-Ray](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Strands Agents SDK Documentation – Controlled Agent Orchestration](https://strandsagents.com/latest/)

![Event 3 Participation Photo](/fcj-workshop-NguyenHuyPhong/images/4-event/event3.jpg)