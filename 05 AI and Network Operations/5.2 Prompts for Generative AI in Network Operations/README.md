# 5.2 Prompts for Generative AI in Network Operations

**Exam topic:** Select a prompt to send to a generative AI system to support network operations considering prompt components such as data classification, output format, persona, and instructions.

**Domain:** 5.0 AI, and Network Operations and Management (10%) · **Status:** Baseline theory · **Lab:** small exercise (write and compare prompts)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic. This topic is new in CCNA v2.0.

## 📝 Plain summary

A generative AI system gives better answers when the question is well built. A good prompt says who the AI should act as (persona), exactly what to do (instructions), what information it may use (context and data, after checking that the data may be shared), and in what shape the answer should come back (output format). On the exam you pick the best prompt from several options, so you need to spot what each one is missing or does wrong.

## 📚 Theory

### Prompt components

| Component | Question it answers | Network example |
|---|---|---|
| **Persona** (role) | Who should the AI act as? | "You are a senior network engineer who knows Cisco IOS XE." |
| **Instructions** (task) | What exactly should it do? | "Find why OSPF neighbours on Gi0/0/1 do not reach FULL. List likely causes in order." |
| **Context / input data** | What facts does it work from? | The relevant `show ip ospf interface` and `show ip ospf neighbor` output |
| **Constraints** | What must it not do or assume? | "Do not suggest a reload. Only use commands valid on IOS XE 17." |
| **Output format** | What shape should the answer take? | "Answer as a table: cause, evidence from the output, fix command." |
| **Data classification** | May this data be sent to this AI system at all? | Remove passwords, keys, public IPs and customer names before pasting |

The exam names four components: data classification, output format, persona and instructions [6]. Cisco's own guidance for prompts and chatbots uses the same parts: a persona or role, specific instructions, context, and an output format placed clearly in the prompt [1][2][3]. Cisco's AI Assistant prompt guide also asks for clarity, context and a stated purpose [3].

### Data classification

Organisations label data by sensitivity, for example **public, internal, confidential, restricted**. Before putting device output into a prompt, check:

- **Which AI system**: an internal, approved model, or a public service? Check where the provider stores the data and whether prompts are used to train its models; Cisco publishes these answers for its own AI Assistant [4].
- **What the data contains**: passwords and secrets (`enable secret`, SNMP communities, pre-shared keys, TACACS+/RADIUS keys), certificates, public IP plans, customer or personal data.
- **Policy**: many companies have an acceptable-use policy for generative AI and assess AI tools before confidential data is allowed in them [5].

Practical rule: **sanitise** (remove or mask secrets and identifying data) before sending, and send only what the task needs.

### Comparing prompts: an example

> **A.** "Why is my network slow?"
>
> **B.** "Here is my full running-config including passwords. Fix it."
>
> **C.** "You are a Cisco network engineer. Using the sanitised `show interfaces Gi1/0/1` output below, identify any duplex or error problems. List each finding as a table with columns: counter, value, meaning, recommended action. Output: [sanitised output pasted]"
>
> **D.** "Write me something about interfaces in a nice style."

**C** is best: persona, clear instructions, sanitised input, a defined output format. A has no context or format. B leaks secrets and gives no clear task. D has no task, data or useful format.

### Using the answer

Treat AI output as a **suggestion to verify** (see 5.1): check every command exists on the platform, compare claims with real device output, and test changes in a lab or during a change window.

## 🧪 Exercise

Write three prompts for the same OSPF fault (weak, medium, strong), sanitise a real `show` output from a lab, and compare the answers.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Generative AI | AI that produces new text, code or images from a prompt |
| Prompt | The input text given to a generative AI model |
| Persona | The role the AI is told to take |
| Data classification | Labelling data by how sensitive it is, which decides where it may go |
| Sanitise | Remove or mask sensitive values before sharing data |
| Hallucination | AI output that sounds right but is false |

## 🔗 Sources

1. Cisco, *AI Security Reference Architectures*, section on chatbot and prompt design (persona, instructions, examples, output format): <https://www.cisco.com/site/us/en/learn/topics/artificial-intelligence/ai-security-reference-architecture.html>
2. Cisco Outshift, *Prompt intelligence versus prompt engineering*, section on prompt structure (role, instructions, input data, output format): <https://outshift.cisco.com/blog/ai-ml/prompt-intelligence-versus-prompt-engineering>
3. Cisco, *Cisco AI Assistant User Guide*, chapter "Prompt Guide for Cisco AI Assistant" (clarity, context, purpose): <https://www.cisco.com/c/en/us/td/docs/security/cdo/ai-assistant/cisco-ai-assistant-user-guide/m_prompt-guide-for-cisco-ai-assistant.html>
4. Cisco, *Cisco AI Assistant User Guide*, chapter "Cisco AI Assistant FAQ" (data classification taxonomy, confidential input, data handling): <https://www.cisco.com/c/en/us/td/docs/security/cdo/ai-assistant/cisco-ai-assistant-guide/m_cisco-ai-assistant-faq.html>
5. Cisco UK & Ireland Blog, *Putting secure AI firmly on the agenda* (generative AI acceptable-use policy and AI impact assessment): <https://gblogs.cisco.com/uki/putting-secure-ai-firmly-on-the-agenda/>
6. Cisco, *200-301 CCNA v2.0 Exam Topics*, topic 5.2 (the exam wording for prompt components): <https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf>
