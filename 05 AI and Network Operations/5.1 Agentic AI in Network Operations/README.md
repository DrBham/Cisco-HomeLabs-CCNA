# 5.1 Agentic AI in Network Operations

**Exam topic:** Describe the role of agentic AI in network operations.

**Domain:** 5.0 AI, and Network Operations and Management (10%) · **Status:** Baseline theory · **Lab:** none (describe-level topic)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic. This topic is new in CCNA v2.0, so most material comes from Cisco itself; vendor descriptions are marked as such.

## 📝 Plain summary

A chatbot answers a question and stops. An **AI agent** is given a goal and works towards it by itself: it makes a plan, uses tools (such as running `show` commands or querying a monitoring system), looks at the results, and decides the next step. **Agentic AI** is a system of such agents. In network operations it can watch telemetry, find the cause of a fault, propose or apply a fix, and check that the fix worked, with a human approving the risky steps. The CCNA exam also expects you to judge the output of such systems, not trust it blindly.

## 📚 Theory

### From automation to agents

| Level | What it does | Example |
|---|---|---|
| Scripted automation | Runs fixed steps written by a person | An Ansible playbook that backs up configs every night |
| AIOps / generative AI assistant | Analyses data or answers questions; a human acts | "Summarise these syslog messages" |
| **Agentic AI** | Pursues a goal: plans, calls tools, evaluates results, acts, repeats | "Find why branch 12 users cannot reach the CRM and fix it" |

Cisco describes agentic AI systems as ones that perceive information, plan complex tasks and carry out decisions on their own; a single AI agent does prediction and generation, while the agentic system plans and executes tasks [1]. Cisco's Outshift group names three building blocks of an agent: **planning and reasoning**, **tool access** (APIs, CLI, other services) and **memory** of past steps [2].

### The agentic loop

```mermaid
flowchart LR
  S["Sense<br/>telemetry, logs, alerts"] --> D["Diagnose<br/>correlate, find root cause"]
  D --> P["Plan<br/>propose a change"]
  P --> H{"Human approval<br/>(guardrail)"}
  H -->|approved| A["Act<br/>apply the change"]
  A --> V["Validate<br/>did it work?"]
  V --> S
```

Cisco's AgenticOps material describes agents that detect anomalies, correlate real-time telemetry, act to resolve issues, and validate the result, with every step **auditable and approved by an engineer**, who can review, confirm or revert it [3][4]. (Vendor description of Cisco's product direction.)

### Roles in network operations

| Task | What an agent can do |
|---|---|
| Monitoring | Watch telemetry and logs continuously; spot anomalies earlier than threshold alarms |
| Troubleshooting | Suggest possible causes, then test them step by step the way engineers do together [5], for example with `show` commands, pings and path traces |
| Change management | Draft a configuration change, test it (for example against a digital twin), and apply it after approval |
| Documentation | Compare the live network with diagrams and records (compare topic 2.3) |
| Ticket handling | Gather evidence and a first diagnosis before a human picks up the ticket |

### Risks and the engineer's role

- **Hallucination**: a language model can produce confident but wrong output, such as a command that does not exist on that platform.
- **Blast radius**: an agent with write access can break many devices quickly.
- **Data exposure**: configurations contain passwords, keys and addresses (see 5.2 data classification).

Controls: least-privilege tool access (read-only first), human approval for changes, change windows and rollback, audit logs of every agent action [3]. The engineer verifies the agent's evidence against real device output, exactly the skill the rest of the CCNA builds.

## 📖 Glossary

| Term | Meaning |
|---|---|
| AI agent | Software that pursues a goal by planning, using tools and evaluating results |
| Agentic AI | A system of one or more AI agents working towards goals with some autonomy |
| LLM | Large language model: the AI model that reads and writes text |
| Tool | Any function an agent may call: CLI, API, database query |
| Guardrail | A rule or check that limits what an agent may do |
| Telemetry | Data a network streams about its state (counters, logs, events) |
| Digital twin | A virtual copy of the network used to test changes safely |

## 🔗 Sources

1. Cisco, *What Is Agentic AI?* (Cisco Learn topic page), sections on how agentic AI works and AI agents vs agentic AI: <https://www.cisco.com/site/us/en/learn/topics/artificial-intelligence/what-is-agentic-ai.html>
2. Cisco Outshift, *What are AI agents?*, sections on planning and reasoning, tools and memory: <https://outshift.cisco.com/blog/ai-ml/what-are-ai-agents>
3. Cisco, *AgenticOps for Enterprise Networking* (solution page, vendor description): <https://www.cisco.com/site/us/en/solutions/artificial-intelligence/agentic-ops/net-ops/index.html>
4. Cisco Blogs, *AgenticOps: How Cisco is Rewiring Network Operations for the AI Age* (vendor description): <https://blogs.cisco.com/innovation/network-operations-for-the-ai-age>
5. Cisco Outshift, *Agentic AI for troubleshooting and change management*: <https://outshift.cisco.com/blog/ai-ml/agentic-ai-for-troubleshooting-and-change-management>
