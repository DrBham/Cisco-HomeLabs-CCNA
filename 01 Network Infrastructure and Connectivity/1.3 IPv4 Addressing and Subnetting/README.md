# 1.3 IPv4 Addressing and Subnetting

**Exam topic:** Troubleshoot IPv4 address configuration, assignment, and subnetting (public and private).

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Every device on an IPv4 network needs an address, a mask that says which part of the address is the network, and a default gateway to leave its own network. Subnetting cuts one block of addresses into smaller networks of the right size. Most "it cannot reach anything" problems come down to one of these three values being wrong.

## 📚 Theory

### Address and mask

An IPv4 address is 32 bits, written as four decimal numbers (octets) from 0 to 255, for example `192.168.10.25`. The **subnet mask** is also 32 bits: the `1` bits mark the network part, the `0` bits mark the host part [1]. The mask can be written in dotted decimal (`255.255.255.0`) or as a prefix length that counts the `1` bits (`/24`), called CIDR notation [2].

| Prefix | Mask | Addresses | Usable hosts (2^h − 2) |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 (point-to-point links only) [3] |
| /32 | 255.255.255.255 | 1 | 1 (a single host route or loopback) |

In every subnet the first address (all host bits 0) is the **network address** and the last (all host bits 1) is the **broadcast address**. Neither can be given to a host, which is why usable hosts = 2^h − 2, where h is the number of host bits [1]. The /31 is the exception: RFC 3021 lets both addresses be used on a point-to-point link [3].

### Subnetting step by step

Example: split `192.168.5.0/24` into subnets of at least 25 hosts.

1. Host bits needed: 2^5 − 2 = 30 ≥ 25, so 5 host bits.
2. New prefix: 32 − 5 = /27, mask `255.255.255.224`.
3. Block size: 256 − 224 = 32. Subnets start at .0, .32, .64, .96, .128, .160, .192, .224.
4. For the subnet `192.168.5.32/27`: network `.32`, first host `.33`, last host `.62`, broadcast `.63`.

The Cisco subnetting guide works the same kind of example and explains how borrowing host bits creates subnets [1].

**VLSM** (variable-length subnet masking) uses different masks for different subnets, so a 2-host router link gets a /30 while a 100-user LAN gets a /25. Assign the largest subnets first [1], which keeps the blocks aligned and stops them overlapping.

### Public and private addresses

RFC 1918 reserves three blocks for private networks. They are not routed on the Internet, so a router doing NAT must translate them to a public address (topic 4.3) [4].

| Block | Range | Old class |
|---|---|---|
| `10.0.0.0/8` | 10.0.0.0 – 10.255.255.255 | A |
| `172.16.0.0/12` | 172.16.0.0 – 172.31.255.255 | B |
| `192.168.0.0/16` | 192.168.0.0 – 192.168.255.255 | C |

Other special ranges to recognise when troubleshooting [5]:

| Range | Use |
|---|---|
| `127.0.0.0/8` | Loopback (the host itself) |
| `169.254.0.0/16` | Link-local (APIPA): a host picks one when DHCP fails |
| `100.64.0.0/10` | Shared address space for carrier-grade NAT |
| `0.0.0.0/8` | "This network", used before a host has an address |

A host showing `169.254.x.x` almost always means it did not get an answer from a DHCP server (see 1.6 and 1.7).

### Configuring and checking on IOS

```text
interface GigabitEthernet0/0/0
 ip address 192.168.5.33 255.255.255.224
 no shutdown
```

The network and broadcast addresses of a subnet are reserved, so neither can be an interface address [6]. Subnets on different interfaces must not overlap either; the lab will show how IOS reacts when they do.

### Troubleshooting checklist

| Symptom | Likely cause |
|---|---|
| Host reaches its own subnet but nothing else | Wrong or missing default gateway |
| Host reaches some hosts on its subnet but not others | Wrong mask on one side, so they disagree on what is "local" |
| `% ... overlaps with ...` on a router | Two interfaces in the same subnet |
| Host has `169.254.x.x` | DHCP failed |
| Duplicate address warning | Two hosts with the same static address, or a static address inside the DHCP pool |

Commands: `show ip interface brief`, `show ip interface <id>`, `show running-config interface <id>`, `ping`, and on hosts `ipconfig` / `ip address` (topic 1.6).

## 🧪 Lab

Planned in Packet Tracer: a VLSM plan for several LANs and links, then fixing seeded mistakes (wrong mask, wrong gateway, overlapping subnet).

## 📖 Glossary

| Term | Meaning |
|---|---|
| Octet | 8 bits; one of the four numbers in an IPv4 address |
| Prefix length | The number of network bits, written after a slash, for example /24 |
| CIDR | Classless Inter-Domain Routing: addressing with any prefix length instead of fixed classes |
| Network address | First address of a subnet; names the subnet itself |
| Broadcast address | Last address of a subnet; reaches every host in it |
| Default gateway | The router address a host sends traffic to when the destination is not on its subnet |
| VLSM | Using different prefix lengths inside one address block |
| APIPA | Automatic Private IP Addressing: the 169.254.x.x address a host gives itself when DHCP fails |

## 🔗 Sources

1. Cisco, *Configure IP Addresses and Unique Subnets for New Users* (Document 13788), sections "Understand IP Addresses", "Network Masks", "Understand Subnetting", "Examples" and "VLSM Example": <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html>
2. IETF, RFC 4632 *Classless Inter-domain Routing (CIDR)*, section 3.1 "Basic Concept and Prefix Notation": <https://datatracker.ietf.org/doc/html/rfc4632#section-3.1>
3. IETF, RFC 3021 *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*, section 2: <https://datatracker.ietf.org/doc/html/rfc3021#section-2>
4. IETF, RFC 1918 *Address Allocation for Private Internets*, section 3 "Private Address Space": <https://datatracker.ietf.org/doc/html/rfc1918#section-3>
5. IETF, RFC 6890 *Special-Purpose IP Address Registries*, section 2.2.2 "IPv4 Special-Purpose Address Registry Entries": <https://datatracker.ietf.org/doc/html/rfc6890#section-2.2.2>
6. Cisco, *IP Addressing Configuration Guide, IOS XE 17.x*, chapter "Configuring IPv4 Addresses": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-ipv4-addr-0.html>
