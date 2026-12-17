<div align="center">

# Cisco CCNA Home Labs

**My path from networking fundamentals to the Cisco CCNA (200-301 v2.0): theory notes, Packet Tracer labs and an honest progress log**

![Exam](https://img.shields.io/badge/Cisco-CCNA%20200--301%20v2.0-1ba0d7?style=flat-square)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.0.1-0f766e?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-29%20of%2029%20baseline-2563eb?style=flat-square)
![Labs](https://img.shields.io/badge/Labs-0%20done-9ca3af?style=flat-square)

</div>

## 📝 Plain summary

The Cisco Certified Network Associate (CCNA) is an entry-level certification that proves you can build, run and fix a small to medium business network. This repository is my study log for it. For every topic on the official exam outline there is a page of theory with sources, and for the hands-on topics there is a lab that I build in Cisco Packet Tracer (a free network simulator) and explain step by step. The progress tables below show where I am. The final entry will be the exam result.

Before this I finished two MikroTik home-lab projects, [MTCNA](https://github.com/DrBham/Mikrotik-HomeLabs-MTCNA) and [MTCRE](https://github.com/DrBham/Mikrotik-HomeLabs-MTCRE). The CCNA adds the Cisco IOS command line, switching in depth, and the new v2.0 topics on AI and automation.

> [!NOTE]
> Every topic page starts as **baseline theory**: a summary built from official sources (Cisco documentation, RFCs, IEEE). As I study each topic I rewrite the page in my own words, and its status changes to **My notes**. Labs are added as I complete them.

## 🧭 How I study each topic

```mermaid
flowchart LR
  A["Read the theory<br/>(official sources)"] --> B["Write my own notes"]
  B --> C["Replace the baseline<br/>page with my notes"]
  C --> D["Build the lab<br/>(Packet Tracer)"]
  D --> E["Explain the lab back:<br/>topology, addressing,<br/>packet flow, failures"]
  E --> F["Quiz, easy to hard"]
```

A lab only counts as done when I can explain it without notes: why each device and address is there, which MAC and IP addresses a packet carries at every hop, what each command does, and what breaks when something is removed.

## 📊 Progress

| Domain | Exam weight | Topics | Baseline theory | My notes | Labs |
|---|---|---|---|---|---|
| [1.0 Network Infrastructure and Connectivity](<01 Network Infrastructure and Connectivity/>) | 25% | 7 | ✅ 7/7 | 0/7 | 0 |
| [2.0 Switching and Network Access](<02 Switching and Network Access/>) | 25% | 5 | ✅ 5/5 | 0/5 | 0 |
| [3.0 IP Routing](<03 IP Routing/>) | 20% | 4 | ✅ 4/4 | 0/4 | 0 |
| [4.0 Network Services and Security](<04 Network Services and Security/>) | 20% | 7 | ✅ 7/7 | 0/7 | 0 |
| [5.0 AI, and Network Operations and Management](<05 AI and Network Operations/>) | 10% | 6 | ✅ 6/6 | 0/6 | 0 |

## 📋 Outline coverage

All 29 topics of the [CCNA v2.0 exam topics](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf). Status: 📘 Baseline theory · ✍️ My notes · 🧪 Lab done.

### 1.0 Network Infrastructure and Connectivity (25%)

| # | Topic | Status | Lab platform |
|---|---|---|---|
| 1.1 | [Interface and cable issues](<01 Network Infrastructure and Connectivity/1.1 Interface and Cable Issues/>) | 📘 | Packet Tracer |
| 1.2 | [Hypervisors, VMs and containers](<01 Network Infrastructure and Connectivity/1.2 Hypervisors, VMs and Containers/>) | 📘 | theory only |
| 1.3 | [IPv4 addressing and subnetting](<01 Network Infrastructure and Connectivity/1.3 IPv4 Addressing and Subnetting/>) | 📘 | Packet Tracer |
| 1.4 | [IPv6 addressing](<01 Network Infrastructure and Connectivity/1.4 IPv6 Addressing/>) | 📘 | Packet Tracer |
| 1.5 | [Wireless principles](<01 Network Infrastructure and Connectivity/1.5 Wireless Principles/>) | 📘 | Packet Tracer |
| 1.6 | [Client connectivity on Windows, macOS and Linux](<01 Network Infrastructure and Connectivity/1.6 Client Connectivity on Windows, macOS and Linux/>) | 📘 | my own laptop + Packet Tracer |
| 1.7 | [DHCPv4 client, server and relay](<01 Network Infrastructure and Connectivity/1.7 DHCPv4 Client, Server and Relay/>) | 📘 | Packet Tracer |

### 2.0 Switching and Network Access (25%)

| # | Topic | Status | Lab platform |
|---|---|---|---|
| 2.1 | [Switch-to-switch and switch-to-router connectivity](<02 Switching and Network Access/2.1 Switch-to-Switch and Switch-to-Router Connectivity/>) | 📘 | Packet Tracer |
| 2.2 | [Edge port attributes](<02 Switching and Network Access/2.2 Edge Port Attributes/>) | 📘 | Packet Tracer |
| 2.3 | [CDP and LLDP](<02 Switching and Network Access/2.3 CDP and LLDP/>) | 📘 | Packet Tracer |
| 2.4 | [Layer 2 and Layer 3 troubleshooting tools](<02 Switching and Network Access/2.4 Layer 2 and Layer 3 Troubleshooting Tools/>) | 📘 | Packet Tracer |
| 2.5 | [Rapid PVST+ spanning tree](<02 Switching and Network Access/2.5 Rapid PVST+ Spanning Tree/>) | 📘 | Packet Tracer |

### 3.0 IP Routing (20%)

| # | Topic | Status | Lab platform |
|---|---|---|---|
| 3.1 | [Reading the routing table](<03 IP Routing/3.1 Reading the Routing Table/>) | 📘 | Packet Tracer |
| 3.2 | [IPv4 and IPv6 static routing](<03 IP Routing/3.2 IPv4 and IPv6 Static Routing/>) | 📘 | Packet Tracer |
| 3.3 | [Single-area OSPFv2 and OSPFv3](<03 IP Routing/3.3 Single-Area OSPFv2 and OSPFv3/>) | 📘 | Packet Tracer |
| 3.4 | [First hop redundancy (HSRP and VRRP)](<03 IP Routing/3.4 First Hop Redundancy (HSRP and VRRP)/>) | 📘 | Packet Tracer (HSRP) |

### 4.0 Network Services and Security (20%)

| # | Topic | Status | Lab platform |
|---|---|---|---|
| 4.1 | [Local users and AAA (TACACS+ and RADIUS)](<04 Network Services and Security/4.1 Local Users and AAA (TACACS+ and RADIUS)/>) | 📘 | Packet Tracer |
| 4.2 | [SFTP and SCP file transfer](<04 Network Services and Security/4.2 SFTP and SCP File Transfer/>) | 📘 | GNS3 or Packet Tracer |
| 4.3 | [NAT and PAT](<04 Network Services and Security/4.3 NAT and PAT/>) | 📘 | Packet Tracer |
| 4.4 | [DNS records](<04 Network Services and Security/4.4 DNS Records/>) | 📘 | Packet Tracer |
| 4.5 | [IPsec VPNs](<04 Network Services and Security/4.5 IPsec VPNs/>) | 📘 | theory; optional Packet Tracer demo |
| 4.6 | [IPv4 access control lists](<04 Network Services and Security/4.6 IPv4 Access Control Lists/>) | 📘 | Packet Tracer |
| 4.7 | [Layer 2 security features](<04 Network Services and Security/4.7 Layer 2 Security Features/>) | 📘 | Packet Tracer |

### 5.0 AI, and Network Operations and Management (10%)

| # | Topic | Status | Lab platform |
|---|---|---|---|
| 5.1 | [Agentic AI in network operations](<05 AI and Network Operations/5.1 Agentic AI in Network Operations/>) | 📘 | theory only |
| 5.2 | [Prompts for generative AI](<05 AI and Network Operations/5.2 Prompts for Generative AI in Network Operations/>) | 📘 | prompt exercise |
| 5.3 | [Network management approaches](<05 AI and Network Operations/5.3 Network Management Approaches/>) | 📘 | theory only |
| 5.4 | [SNMP](<05 AI and Network Operations/5.4 SNMP/>) | 📘 | Packet Tracer |
| 5.5 | [Configuration management with Ansible](<05 AI and Network Operations/5.5 Configuration Management with Ansible/>) | 📘 | GNS3 |
| 5.6 | [Syslog messages](<05 AI and Network Operations/5.6 Syslog Messages/>) | 📘 | Packet Tracer |

## 🗓️ Journey timeline

| When | Milestone |
|---|---|
| 2026-05-20 | Cisco announced CCNA v2.0 (first exam day 2027-02-03) |
| 2026-12-17 | Started this repository: baseline theory with checked sources for all 29 topics |
| 2026-12 | Started topic-by-topic study: own notes, labs and quizzes |
| 2027-02-03 | First day the CCNA v2.0 exam can be taken |
| Pending | Exam result |

## 🧰 Tools

| Tool | Used for |
|---|---|
| Cisco Packet Tracer 9.0.1 | Most labs: routers, switches, wireless, servers |
| GNS3 | Labs Packet Tracer cannot do: Ansible, full SFTP/SCP, some IOS XE features |
| Windows PowerShell / Command Prompt | Client connectivity checks (topic 1.6) |

## 🚀 Using this repository

1. Open a topic folder from the coverage tables. Its `README.md` holds the theory, the commands and the numbered sources.
2. When a topic has a finished lab, it sits in that domain's `Labs/` folder as `Labs/LAB-XX <name>/`, with its own README, the Packet Tracer file (`.pkt`) and the device configurations.
3. To open a lab, install [Cisco Packet Tracer](https://www.netacad.com/resources/lab-downloads?courseLang=en-US) (free with a Cisco Networking Academy account), then choose **File > Open** and select the `.pkt` file. The topology from the lab README appears with every device already configured.

## 📖 Glossary

| Term | Meaning |
|---|---|
| CCNA | Cisco Certified Network Associate, Cisco's entry-level networking certification |
| Cisco IOS / IOS XE | The operating system on Cisco routers and switches, configured through a command line (CLI) |
| Packet Tracer | Cisco's free network simulator for building and testing networks on a PC |
| GNS3 | An emulator that runs real router software images; used when Packet Tracer lacks a feature |
| Exam topic | One numbered line of Cisco's official outline, such as 3.3 (OSPF) |
| Baseline theory | My starting page for a topic, built from official sources, before I rewrite it in my own words |
| IP address / MAC address | The Layer 3 address that routes a packet across networks / the Layer 2 address of a network card on the local link |

## 🔗 Sources policy

Every theory claim cites the exact page or section that explains it, in this order of preference: Cisco documentation (configuration guides, technotes), then RFC and IEEE standards, then Cisco Press books. Community posts are never the main source. Each topic page lists its sources at the bottom, numbered to match the citations in the text.

## 👤 Author

**DrBham**: networking student, building towards the CCNA one topic and one lab at a time.
