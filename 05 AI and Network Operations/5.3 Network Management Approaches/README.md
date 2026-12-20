# 5.3 Network Management Approaches

**Exam topic:** Describe network management approaches (device-based, cloud-based, controller-based, automation-based, and infrastructure as code).

**Domain:** 5.0 AI, and Network Operations and Management (10%) · **Status:** Baseline theory · **Lab:** none (describe-level topic)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

There are several ways to run a network. The oldest is logging in to each device and typing commands. A controller, on site or in the cloud, can instead manage many devices from one place. Automation tools push the same change to hundreds of devices with a script. Infrastructure as code goes one step further: the desired network is written in files kept under version control, and tools make the real network match those files. Most companies mix these approaches.

## 📚 Theory

### The five approaches

| Approach | How changes are made | Strengths | Weaknesses |
|---|---|---|---|
| **Device-based** | Engineer logs in to each device (SSH, console) and uses the CLI or a GUI | Full control, no extra systems, works when everything else is down | Slow at scale, inconsistent configs, human error |
| **Controller-based** | A central controller on premises holds the policy and configures devices through APIs (southbound) | One view of the network, consistent policy, assurance and analytics | Controller must be designed, licensed and kept available |
| **Cloud-based** | Devices connect out to a vendor cloud dashboard that configures and monitors them | No local servers, easy for many small sites, fast deployment | Needs a subscription [2] and depends on Internet access; features can differ from the on-premises controller [2] |
| **Automation-based** | Scripts and tools (Ansible, Python) push configuration and collect data | Fast, repeatable, fewer typos | Needs scripting skills; a bad script spreads mistakes quickly |
| **Infrastructure as code (IaC)** | Desired state is written in files (YAML, Terraform), stored in Git, reviewed, then applied by tools | Version history, peer review, testing, rollback, documentation that is always current | Process and skills change; drift if people still change devices by hand [3] |

Cisco examples: **Catalyst Center** (formerly DNA Center) is an on-premises controller; the **Meraki dashboard** is cloud management; Cisco offers both and hybrid combinations [1][2].

### Controller-based architecture

```mermaid
flowchart TB
  APP["Apps, scripts, ITSM<br/>(northbound REST API)"] <--> C["Controller<br/>policy, inventory, assurance"]
  C <--> D1["Switch"]
  C <--> D2["Router"]
  C <--> D3["Access point"]
```

- **Northbound API**: how applications and scripts talk to the controller (usually REST with JSON).
- **Southbound API / protocols**: how the controller talks to devices (NETCONF, RESTCONF, CLI over SSH, SNMP, CAPWAP for APs).
- **Underlay / overlay**: in software-defined networks the physical network (underlay) carries virtual networks (overlay) built by the controller.
- **Intent-based networking**: the engineer states the desired result ("guests may only reach the Internet"); the controller translates it into device configuration and checks it stays true.

### Automation and IaC terms

| Term | Meaning |
|---|---|
| Declarative | Describe the desired end state; the tool works out the steps (Terraform, most Ansible modules) [3] |
| Imperative | Describe the exact steps to run |
| Idempotent | Running the same automation twice gives the same result and changes nothing the second time |
| Configuration drift | The real device config slowly differs from the intended one |
| Source of truth | The one place (often a Git repo or database) that defines what the network should be. Cisco's Network as Code project is an example of network settings written as data models [4] |
| CI/CD pipeline | Automatic tests and deployment each time the code in Git changes |

### Choosing

| Situation | Usual fit |
|---|---|
| Small lab or a single device fault | Device-based CLI |
| Large campus, strict policy, on-premises data requirement | Controller-based (Catalyst Center) [1] |
| Many small branches, few local engineers | Cloud-based (Meraki) [1] |
| Repeated changes across many devices | Automation (see 5.5) |
| Mature team wanting review, history and testing | Infrastructure as code |

## 📖 Glossary

| Term | Meaning |
|---|---|
| Controller | Central software that manages many network devices |
| API | Application Programming Interface: a defined way for programs to talk to each other |
| REST / JSON | A common web API style / its usual data format |
| NETCONF / RESTCONF | Standard protocols for configuring devices through structured data models |
| Git | Version control system that records every change to files |
| Terraform | A widely used IaC tool that applies declarative configuration files |

## 🔗 Sources

1. Cisco Blogs, *Cloud, On-Premises, Hybrid Networks: How to Choose the Right Management Solution*: <https://blogs.cisco.com/networking/cloud-on-premises-hybrid-networks-how-to-choose-the-right-management-solution>
2. Cisco, *Cloud Monitoring for Catalyst FAQ* (differences between Catalyst Center and Meraki dashboard management): <https://www.cisco.com/c/en/us/products/collateral/networking/wireless/wireless-lan-controllers/nb-06-cloud-mon-catalyst-faq-cte-en.html>
3. Red Hat, *What is Infrastructure as Code (IaC)?*, sections on the two approaches (declarative and imperative), IaC benefits and IaC best practices: <https://www.redhat.com/en/topics/automation/what-is-infrastructure-as-code-iac>
4. Cisco, *Network as Code* documentation, "Data Models" for IOS XE (example of network configuration written as data): <https://netascode.cisco.com/docs/data_models/iosxe/device/static_route/>
