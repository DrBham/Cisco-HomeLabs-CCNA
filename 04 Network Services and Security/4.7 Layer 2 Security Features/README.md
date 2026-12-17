# 4.7 Layer 2 Security Features

**Exam topic:** Configure Layer 2 security features: (a) DHCP snooping, (b) dynamic ARP inspection, (c) storm control, (d) RA guard, (e) port security.

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

An attacker who plugs into an office switch port, or a careless user with a home router, can cause real damage at Layer 2: hand out fake IP settings, pretend to be the default gateway, flood the network, or announce a fake IPv6 router. Access switches have built-in features that stop each of these at the port where it starts. They work by deciding which ports are trusted and by checking what each untrusted port is allowed to send.

## 📚 Theory

### Overview

| Feature | Stops | Works by |
|---|---|---|
| DHCP snooping | Rogue DHCP servers, DHCP starvation | Allowing DHCP server messages only from trusted ports; building a binding table |
| Dynamic ARP inspection | ARP spoofing / poisoning (man-in-the-middle) | Checking ARP packets against the DHCP snooping binding table |
| Storm control | Broadcast, multicast or unicast floods | Dropping traffic above a set level |
| RA guard | Rogue IPv6 routers | Blocking Router Advertisements on host ports |
| Port security | Unknown devices, MAC flooding | Limiting which and how many MAC addresses a port may use |

### 4.7.a DHCP snooping

- All ports are **untrusted** by default. Mark ports toward the real DHCP server (and uplinks) as **trusted** [1].
- On untrusted ports the switch drops DHCP **server** messages (OFFER, ACK, NAK), so a rogue server on a user port cannot answer clients [1].
- It records each lease in the **binding table**: MAC, IP, lease time, VLAN, port [1]. DAI and IP Source Guard use this table.
- `ip dhcp snooping limit rate` caps DHCP packets per second on a port against starvation attacks.

```text
ip dhcp snooping
ip dhcp snooping vlan 10,20
interface GigabitEthernet1/0/48
 description Uplink to DHCP server side
 ip dhcp snooping trust
interface range GigabitEthernet1/0/1 - 24
 ip dhcp snooping limit rate 15
```

Note: by default the switch inserts **option 82** into client requests. If the relay or server does not expect it, clients get no address; `no ip dhcp snooping information option` is a common fix in labs.

Verify: `show ip dhcp snooping`, `show ip dhcp snooping binding`.

### 4.7.b Dynamic ARP inspection (DAI)

ARP has no authentication, so a host can claim "I am 192.168.10.1" and receive the gateway's traffic. DAI checks every ARP packet on **untrusted** ports against the DHCP snooping binding table and drops those whose IP-to-MAC pair does not match [2].

- Requires DHCP snooping on the VLAN. Hosts with static addresses need an **ARP ACL** instead [2].
- Trusted ports (uplinks) are not checked.
- Untrusted ports are rate-limited to **15 ARP packets per second** by default; above that the port goes err-disabled [2].

```text
ip arp inspection vlan 10,20
interface GigabitEthernet1/0/48
 ip arp inspection trust
```

Verify: `show ip arp inspection`, `show ip arp inspection statistics`.

### 4.7.c Storm control

Limits broadcast, multicast or unicast traffic on a port to a percentage of bandwidth, bits per second or packets per second. Traffic above the **rising threshold** is dropped until it falls below the **falling threshold**; optionally the port is shut down or a trap is sent [3].

```text
interface GigabitEthernet1/0/5
 storm-control broadcast level 5.00 3.00
 storm-control multicast level 10.00
 storm-control action trap
```

Verify: `show storm-control GigabitEthernet1/0/5 broadcast` [3].

### 4.7.d IPv6 RA guard

IPv6 hosts learn their router and prefix from **Router Advertisements** (see 1.4). A rogue RA can redirect all IPv6 traffic. RA guard, part of IPv6 First Hop Security, blocks RAs arriving on ports where only hosts should be [4].

```text
ipv6 nd raguard policy HOSTS
 device-role host
interface range GigabitEthernet1/0/1 - 24
 ipv6 nd raguard attach-policy HOSTS
```

Verify: `show ipv6 nd raguard policy`.

### 4.7.e Port security

Limits the MAC addresses allowed on an **access** (or trunk) port [5].

```text
interface GigabitEthernet1/0/5
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

| Violation mode | Drops offending traffic | Log / SNMP trap and counter | Port state |
|---|---|---|---|
| **shutdown** (default) | Yes | Yes | **Err-disabled** |
| **restrict** | Yes | Yes | Stays up |
| **protect** | Yes | **No** | Stays up |

- **Sticky** learning writes learned MACs into the running config; save the config to keep them [5].
- Default maximum is 1 MAC. A port with an IP phone and a PC needs a higher maximum [5].
- Recover a shutdown port with `shutdown` / `no shutdown` or `errdisable recovery cause psecure-violation` [5].

Verify: `show port-security`, `show port-security interface Gi1/0/5`, `show port-security address`.

## 🧪 Lab

Planned in Packet Tracer: an access switch with a legitimate and a rogue DHCP server, ARP spoofing attempt, port security with sticky MACs; turn each protection on and show the attack fail.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Rogue DHCP server | An unauthorised device answering DHCP requests |
| Binding table | DHCP snooping's list of which MAC got which IP on which port |
| ARP spoofing | Sending fake ARP replies to redirect traffic |
| Option 82 | DHCP relay agent information option, added by switches and relays |
| Router Advertisement | IPv6 message by which routers announce themselves and the prefix |
| Sticky MAC | A learned MAC address saved into the configuration |
| Err-disabled | Port shut down by the switch after a violation |

## 🔗 Sources

1. Cisco, *Security Configuration Guide, IOS XE Gibraltar 16.10.x (Catalyst 9300)*, chapter "Configuring DHCP", sections "DHCP Snooping", "Trusted and Untrusted Sources", "DHCP Snooping Binding Database" and "Enabling DHCP Snooping": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-10/configuration_guide/sec/b_1610_sec_9300_cg/configuring_dhcp.html>
2. Cisco, *Security Configuration Guide, IOS XE Cupertino 17.9.x (Catalyst 9300)*, chapter "Configuring Dynamic ARP Inspection", sections "Understanding Dynamic ARP Inspection", "Interface Trust States and Network Security", "Rate Limiting of ARP Packets" and "Default Dynamic ARP Inspection Configuration": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_dynamic_arp_inspection.html>
3. Cisco, *Security Configuration Guide, IOS XE 17.15.x (Catalyst 9300)*, chapter "Port-Based Traffic Control", sections "Storm Control", "How Traffic Activity is Measured" and "Configuring Storm Control and Threshold Levels": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-15/configuration_guide/sec/b_1715_sec_9300_cg/configuring_port_based_traffic_control.html>
4. Cisco, *Security Configuration Guide, IOS XE 17.13.x (Catalyst 9300)*, chapter "Configuring IPv6 First Hop Security", sections "IPv6 Router Advertisement Guard" and "How to Configure an IPv6 Router Advertisement Guard Policy": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-13/configuration_guide/sec/b_1713_sec_9300_cg/configuring_ipv6_first_hop_security.html>
5. Cisco, *Security Configuration Guide, IOS XE Cupertino 17.9.x (Catalyst 9300)*, chapter "Port Security", sections "Secure MAC Addresses", "Sticky Secure MAC Addresses", "Security Violations" and "Default Port Security Configuration": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/port_security.html>
