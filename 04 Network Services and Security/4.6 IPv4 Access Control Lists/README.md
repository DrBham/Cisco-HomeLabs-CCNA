# 4.6 IPv4 Access Control Lists

**Exam topic:** Configure IPv4 access control lists (standard, extended, numbered, and named ACLs).

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

An access control list is an ordered list of permit and deny rules that a router checks against each packet. The router reads the list from the top and stops at the first rule that matches. If nothing matches, the packet is dropped by an invisible "deny everything" rule at the end. ACLs filter traffic through interfaces, protect remote login, and also select traffic for other features such as NAT.

## 📚 Theory

### How an ACL is processed

1. Rules (access control entries, ACEs) are checked **top to bottom**.
2. The **first match wins**; later rules are not checked.
3. Every ACL ends with an implicit **`deny any`**. An ACL with only deny lines therefore blocks everything [1].
4. An ACL does nothing until it is applied: `ip access-group <acl> in|out` on an interface [3], or `access-class` on VTY lines [6].
5. One ACL per interface, per direction, per protocol (IPv4/IPv6) [2].

**Direction** is from the router's point of view: `in` = packets arriving on that interface, `out` = packets leaving through it.

### Wildcard masks

ACLs match addresses with a **wildcard mask**: `0` bit = must match, `1` bit = ignore [3][4].

| Match | Address + wildcard | Shortcut |
|---|---|---|
| One host | `192.168.1.10 0.0.0.0` | `host 192.168.1.10` |
| A /24 | `192.168.1.0 0.0.0.255` | |
| A /26 | `192.168.1.64 0.0.0.63` | |
| Anything | `0.0.0.0 255.255.255.255` | `any` [3] |

Quick rule for a subnet: wildcard = `255.255.255.255` − subnet mask.

### Standard vs extended

| | Standard | Extended |
|---|---|---|
| Matches | **Source IP only** | Protocol, source IP, destination IP, ports, flags... |
| Numbers | 1–99, 1300–1999 | 100–199, 2000–2699 |
| Place it | **Close to the destination** (it cannot tell where traffic goes, so near the source it would block too much) [5] | **Close to the source** (stop unwanted traffic early) [5] |

Examples:

```text
! Numbered standard
access-list 10 permit 192.168.1.0 0.0.0.255
access-list 10 deny any

! Numbered extended: allow web from LAN to a server, block the rest of that host
access-list 110 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.80 eq 443
access-list 110 deny ip any host 10.0.0.80
access-list 110 permit ip any any

interface GigabitEthernet0/0/1
 ip access-group 110 in
```

Extended syntax: `permit|deny <protocol> <source> <src-wildcard> [operator port] <destination> <dst-wildcard> [operator port] [established] [log]` [1]. Operators: `eq`, `neq`, `lt`, `gt`, `range`.

### Named ACLs

Named ACLs use a name instead of a number [2]. Each line has a **sequence number**, so you can insert or delete single lines [4]:

```text
ip access-list extended WEB-ONLY
 remark Allow HTTPS to the web server
 10 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.80 eq 443
 20 deny   ip any host 10.0.0.80
 30 permit ip any any
!
ip access-list extended WEB-ONLY
 15 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.80 eq 80   ! inserted between 10 and 20
 no 20                                                       ! delete one line
```

`ip access-list resequence WEB-ONLY 10 10` renumbers lines in steps of 10 [4]. Numbered ACLs can also be edited this way with `ip access-list extended 110`.

### Protecting remote management

```text
ip access-list standard MGMT
 permit 192.168.99.0 0.0.0.255
line vty 0 4
 access-class MGMT in
```

### Verification

| Command | Shows |
|---|---|
| `show access-lists` / `show ip access-lists [name]` | Every rule with its sequence number and **match counters** |
| `show ip interface <id>` | Which ACL is applied in and out |
| `show running-config \| section access-list` | Configuration |
| `clear access-list counters` | Reset counters to watch fresh hits |

### Common mistakes

| Mistake | Result |
|---|---|
| Rule order wrong (broad permit above a specific deny) | The deny is never reached |
| Only deny statements | Implicit deny blocks everything else |
| Applied in the wrong direction | The ACL never sees the traffic |
| Standard ACL near the source | Blocks the source from **every** destination |
| Return traffic forgotten in an inbound ACL | Replies are dropped; use `established` for TCP or a stateful firewall |
| Filtering routing protocols by accident | An inbound ACL without a permit for OSPF (`permit ospf any any`) drops the adjacency |

## 🧪 Lab

Planned in Packet Tracer: three LANs and a server; meet a written policy with standard, extended, numbered and named ACLs; prove each rule with counters and tests.

## 📖 Glossary

| Term | Meaning |
|---|---|
| ACL / ACE | Access control list / one entry (line) in it |
| Implicit deny | The invisible last rule that denies everything not matched |
| Wildcard mask | Mask where 0 bits must match and 1 bits are ignored |
| Inbound / outbound | Filtering packets as they enter / leave an interface |
| `established` | Matches TCP packets with ACK or RST set, i.e. replies to connections already open |

## 🔗 Sources

1. Cisco, *Configure Commonly Used IP ACLs* (Document 26448), sections "Background Information" and "Configure" (syntax and worked examples): <https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html>
2. Cisco, *Security Configuration Guide: Access Control Lists, IOS XE 16.12.x*, chapter "IP Named Access Control Lists", sections "Definition of an Access List", "Named or Numbered Access Lists", "Access List Rules" and "Creating an IP Named Access List": <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/xe-16-12/sec-data-acl-xe-16-12-book/sec-acl-named.html>
3. Cisco, *Security Configuration Guide: Access Control Lists, IOS XE 16.12.x*, chapter "Creating an IP Access List and Applying It to an Interface", sections on standard and extended ACLs and applying them: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/xe-16-12/sec-data-acl-xe-16-12-book/sec-create-ip-apply.html>
4. Cisco, *Security Configuration Guide: Access Control Lists, IOS XE 16.12.x*, chapter "IP Access List Entry Sequence Numbering", sections "Wildcard Mask and Implicit Wildcard Mask", "Sequence Numbering Behavior" and "Sequencing Access-List Entries and Revising the Access List": <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/xe-16-12/sec-data-acl-xe-16-12-book/sec-acl-seq-num.html>
5. Cisco Press, *ACL Concepts*, section "Types of IPv4 ACLs (4.4)" (where to place standard and extended ACLs): <https://www.ciscopress.com/articles/article.asp?p=3089353&seqNum=7>
6. Cisco, *Harden IOS Devices* (Document 13608), section "Control vty and tty Lines" (`access-class`): <https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html>
