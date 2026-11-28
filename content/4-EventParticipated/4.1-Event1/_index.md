---
title: "Event 1 - The Thinking Behind Building the Bot"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Recap: The Thinking Behind Building the Bot

The talkshow **The Thinking Behind Building the Bot**, organized by **CMC Global** in collaboration with the **VietAWS** community, provided practical insights into how to design and operate an **AI Agent**: from problem-solving mindsets in software development and enterprise workflow applications to controlling the boundaries of permissions granted to bots.

---

### 1. General Information

| Item | Details |
| :--- | :--- |
| **Event Name** | Talkshow: The Thinking Behind Building the Bot — CMC Global × VietAWS |
| **Date** | Saturday, 26/09/2026 |
| **Time** | 09:00 – 12:00 (UTC+7) |
| **Location** | 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City |
| **Organizers** | CMC Global × VietAWS |
| **Role** | Attendee |
| **Featured Speakers** | - **Mr. Bui Nhat Truong** – Technical Leader, CMC Global <br> - **Mr. Nguyen Gia Hung** – Head of Solutions Architect, AWS |

---

### 2. Personal Objectives for Attending

- Clearly understand the core difference between a standard text-response chatbot and an **AI Agent** capable of autonomous tool selection (tool calling) and executing chains of actions to achieve a goal.
- Observe how AI Agents are applied to real-world collaboration problems between Business and Developer teams working across different time zones.
- Learn about the rules of the **AI Agent Challenge**, while listening to insights on Cloud & AI skill roadmaps and career orientations from experienced professionals.

---

### 3. Event Proceedings & Key Highlights

#### 3.1. Program Schedule

| Time (UTC+7) | Activity | Key Content |
| :--- | :--- | :--- |
| **09:00 – 09:30** | Buildathon Kickoff | Introduction to the challenge, objectives, evaluation criteria, and an overview of AWS Cloud and GenAI. |
| **09:30 – 09:45** | Ice-breaking | Networking and ice-breaking activities among attendees. |
| **09:45 – 10:30** | Talkshow: Building a Career in Cloud & AI | Sharing practical industry perspectives, project experience, and career opportunities. |
| **10:30 – 10:45** | Q&A | Direct Q&A session covering AWS, GenAI, certifications, and technical challenges. |
| **10:45 – 11:15** | AI Agent Challenge | In-depth discussion on Prompt Engineering, RAG, Knowledge Bases, and core Agent concepts. |
| **11:15 – 11:20** | Closing Remarks | Wrapping up the sharing session, introducing learning materials and community activities. |

#### 3.2. The Thinking Behind Building an AI Agent
The speakers' discussion delved deeply into how an AI Agent ingests context, manages memory, autonomously decides the next processing step, and acts as a teammate supporting developers. Drawing from real-world enterprise software development challenges, the session raised a crucial question: *Which tasks should be delegated to a bot to handle autonomously, and to what extent should a system be granted decision-making authority?* Beyond technical content, the event also created space for students to connect directly, network, and interview with company representatives.

#### 3.3. Live Demo: Cross-Timezone Business – Dev Collaboration and QA
The most impressive part for me was the demo scenario featuring a Business team and a Development team working in two different time zones:
- When the Dev team had finished their working hours, the Business side created a new request ticket for the AI Agent to take over.
- The Agent automatically analyzed the request, executed processing steps within its permitted scope, logged all work progress as well as arising issues, and then sent a consolidated summary notification so the Dev team could catch up immediately at the start of their shift the next day.
- This scenario clearly demonstrated the value of an Agent in maintaining contextual continuity and supporting asynchronous (async) collaboration across departments.

---

### 4. Personal Takeaways

Prior to this talkshow, my perspective on integrating AI into applications was fairly simple: just call an LLM API, stuff in a long prompt, and return the result to the user. However, through the analyses of Mr. Bui Nhat Truong and Mr. Nguyen Gia Hung along with the live demo, I realized the massive gap between "getting a demo to run" and "building an AI Agent that operates reliably in an enterprise":

1. **Shifting Mindset from "Q&A Chatbot" to "Workflow-Executing Agent":**
  - When building student projects, I usually only focused on optimizing the AI's responses to sound smooth. However, in an enterprise environment (such as cross-timezone Business – Dev collaboration), the true value of a bot lies in its ability to **accurately read ticket context, select the right authorized tools to process tasks, and hand over a coherent status** for humans to take over.
  - I learned how to design clear orchestration flows: the LLM only serves to reason about the next step, while my backend code is responsible for directly executing tools, verifying results, and determining stopping conditions.

2. **Clearly Separating Context, Memory, and RAG in System Design:**
- Previously, I tended to lump everything into chat history or dump it straight into RAG. The session helped me cleanly distinguish these 3 data layers when designing an AI backend:
  - **Context:** Retains only short-term conversational flow within the current active session.
    - **Memory:** Stores long-term task states (such as what step a ticket has reached, where it is blocked, and what open questions remain for the Dev team to pick up the next morning).
    - **RAG (Knowledge Base):** Used strictly to retrieve standardized business documentation as grounding for answers, and must enforce role-based data access control.

3. **Never Surrendering System Privileges to AI (Least Privilege & Human-in-the-Loop):**
- A very practical backend engineering lesson is that **an LLM's reasoning capability cannot replace security authorization mechanisms**. If a bot is granted permissions to modify databases or perform system operations without input parameter validation or human confirmation (*Human-in-the-loop*), it can easily cause severe incidents when misinterpreting context.
  - At the same time, I also saw the importance of logging/tracing every reasoning step and measuring latency and token costs — vital factors that enable developers to debug when a bot behaves unexpectedly.
   
---

### 5. References

- [AWS Documentation – How Amazon Bedrock Agents Work (Orchestration & Execution Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html)
- [AWS Documentation – Amazon Bedrock Knowledge Bases (RAG)](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [AWS Documentation – Enable Session Memory in Amazon Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-memory.html)
- [AWS Documentation – User Confirmation for Action Groups (Human-in-the-Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-confirm.html)
- [AWS Documentation – Monitor Amazon Bedrock Agents with CloudWatch & Traces](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-monitoring.html)

![Event 1 Participation Photo](/fcj-workshop-NguyenHuyPhong/images/4-event/event1.jpg)