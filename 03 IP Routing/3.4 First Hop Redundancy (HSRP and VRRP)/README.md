# 3.4 First Hop Redundancy (HSRP and VRRP)

**Exam topic:** Interpret the operational status of First Hop Redundancy Protocols (HSRP and VRRP).

**Domain:** 3.0 IP Routing (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer, HSRP)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Every PC has exactly one default gateway address. If the router behind that address dies, the PCs are cut off even when a second router sits right next to it. A first hop redundancy protocol lets two or more routers share one **virtual** gateway IP and MAC address. One router answers for it; the other watches and takes over within seconds if the first fails. The PCs never notice the change.

## 📚 Theory

### How it works

```mermaid
flowchart LR
  PC["PC<br/>gateway 192.168.1.254"] --> SW["Switch"]
  SW --> R1["R1 192.168.1.1<br/>Active / Master"]
  SW --> R2["R2 192.168.1.2<br/>Standby / Backup"]
  R1 -.-> V(("Virtual IP 192.168.1.254<br/>Virtual MAC"))
  R2 -.-> V
```

1. The routers form a **group** and exchange hello messages.
2. The highest **priority** wins (default 100; tie: highest interface IP) and owns the virtual IP and **virtual MAC** [1][2].
3. PCs ARP for the virtual IP and get the virtual MAC, so their ARP cache stays valid after a failover.
4. If hellos stop for the hold time, the standby takes over and sends gratuitous ARP so switches relearn where the virtual MAC is.

### HSRP vs VRRP

| | HSRP | VRRP |
|---|---|---|
| Owner | Cisco proprietary | Open standard (RFC 5798 for VRRPv3) [3] |
| Roles | **Active**, **Standby**, others Listen | **Master** (newer docs: primary), **Backup** |
| Virtual IP | Must differ from the routers' own addresses | Can be a real router address (that router is the "owner", priority 255) [2][3] |
| Virtual MAC | v1: `0000.0c07.acXX`; v2: `0000.0c9f.fXXX` (XX = group) [1] | `0000.5e00.01XX` (XX = group, called VRID) [3] |
| Hellos to | v1: `224.0.0.2`, v2: `224.0.0.102`, UDP 1985 [1] | `224.0.0.18`, IP protocol 112 [3] |
| Default timers | Hello 3 s, hold 10 s [1] | Advertisement 1 s; master down ≈ 3 × advertisement + skew [3] |
| Preemption | **Off** by default: `standby 1 preempt` [1] | **On** by default [2] |
| Default priority | 100 | 100 |
| IPv6 | HSRPv2 | VRRPv3 |

**Preemption** means a router with higher priority takes the active/master role back as soon as it is up. Without preemption in HSRP, the router that became active stays active even after the better router returns.

**Object tracking** lowers the priority when an uplink fails (`standby 1 track ...`) [4], so a router that has lost its Internet link hands over the gateway role.

### HSRP states

Initial → Learn → Listen → Speak → Standby → **Active** [1]. Only the Active router forwards traffic for the virtual IP; the Standby is ready; others stay in Listen.

### Reading the output

The outputs below are illustrative examples of the format, not captures from a lab.

```text
R1# show standby brief
                     P indicates configured to preempt.
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0/0     1    110 P Active  local           192.168.1.2     192.168.1.254
```

| Field | Meaning |
|---|---|
| Grp | HSRP group number (must match on all routers of the group) |
| Pri / P | Priority, and P if preemption is on |
| State | This router's role |
| Active / Standby | Which router holds each role (`local` = this router) |
| Virtual IP | The gateway address the hosts use |

```text
R2# show vrrp brief
Interface   Grp  Pri Time  Own Pre State   Master addr     Group addr
Gi0/0/0     1    100 3609      Y  Backup  192.168.1.1     192.168.1.254
```

| Symptom | Likely cause |
|---|---|
| Both routers show Active (or both Master) | Hellos not reaching each other: VLAN, ACL, or different group numbers or versions |
| Higher-priority router stays Standby | HSRP preemption not configured |
| Hosts cannot reach the gateway after failover | Hosts use a router's real IP as gateway instead of the virtual IP |
| State flapping | Unstable link, or tracking that keeps changing the priority |

Configuration (for reference):

```text
interface GigabitEthernet0/0/0
 ip address 192.168.1.1 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 110
 standby 1 preempt
```

## 🧪 Lab

Planned in Packet Tracer: two routers with HSRP for one LAN, read `show standby` on both, then shut the active router's interface and watch the failover with a continuous ping.

## 📖 Glossary

| Term | Meaning |
|---|---|
| FHRP | First Hop Redundancy Protocol: HSRP, VRRP, GLBP |
| Virtual IP / MAC | The shared gateway addresses owned by whichever router is active |
| Preemption | Letting a higher-priority router take the role back |
| Gratuitous ARP | An unrequested ARP reply that updates switches and hosts about a MAC address |
| VRID | Virtual Router ID: the VRRP group number |
| Object tracking | Changing priority based on the state of an interface or route |

## 🔗 Sources

1. Cisco, *First Hop Redundancy Protocols Configuration Guide, IOS XE 16.11.x*, chapter "Configuring HSRP", sections "HSRP Operation", "HSRP Version 2 Design", "HSRP Preemption", "HSRP Priority and Preemption", "HSRP Virtual MAC Addresses and BIA MAC Addresses", "HSRP Messages and States" and "HSRP Timers": <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/xe-16-11/fhp-xe-16-11-book/fhp-hsrp.html>
2. Cisco, *Network Services Configuration Guide, IOS XE 17.x*, chapter "Configuring VRRP", sections "VRRP Operation", "VRRP Router Priority and Preemption" and "VRRP Advertisements": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-vrrp-0.html>
3. IETF, RFC 5798 *Virtual Router Redundancy Protocol (VRRP) Version 3*, section 7.3 "Virtual Router MAC Address", section 5.1.1.4 (IP protocol 112) and section 6.1 "Parameters per Virtual Router": <https://datatracker.ietf.org/doc/html/rfc5798#section-7.3>
4. Cisco, *Understand the Hot Standby Router Protocol Features and Functionality* (Document 9234), section "Interface Tracking": <https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/9234-hsrpguidetoc.html>
