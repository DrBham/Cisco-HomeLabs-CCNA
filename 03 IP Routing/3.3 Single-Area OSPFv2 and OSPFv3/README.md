# 3.3 Single-Area OSPFv2 and OSPFv3

**Exam topic:** Configure single area OSPFv2 for IPv4 and OSPFv3 for IPv6: (a) neighbor adjacencies (excluding authentication), (b) point-to-point, (c) broadcast (DR/BDR selection), (d) router ID.

**Domain:** 3.0 IP Routing (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

OSPF lets routers learn routes from each other automatically. Each router first makes friends with the routers next to it (neighbours), then they swap a full map of every link in the area. Every router runs the same shortest-path calculation on that map and picks the cheapest path to each network. If a link fails, the news spreads and every router recalculates in seconds. OSPFv2 does this for IPv4, OSPFv3 for IPv6.

## 📚 Theory

### Link-state basics

| Item | Meaning |
|---|---|
| Type | Link-state interior gateway protocol, open standard (RFC 2328 for v2, RFC 5340 for v3) [1][2] |
| Algorithm | Dijkstra's shortest path first (SPF) |
| Database | LSDB (link-state database): identical on every router in an area |
| Metric | **Cost** = reference bandwidth / interface bandwidth. Default reference 100 Mb/s, so 100 Mb/s and faster all cost 1 unless `auto-cost reference-bandwidth` is raised [3] |
| AD | 110 |
| Area | A group of routers sharing one LSDB. Single-area OSPF uses only **area 0** (the backbone) |
| Packets | Hello, DBD (database description), LSR (request), LSU (update), LSAck |
| Transport | IP protocol 89; multicast 224.0.0.5 (all OSPF routers) and 224.0.0.6 (DR/BDR); for v3 `ff02::5` and `ff02::6` [1][2] |

### 3.3.d Router ID

Every OSPF router needs a unique 32-bit **router ID (RID)**, written like an IPv4 address (also in OSPFv3). It is chosen in this order [3]:

1. The `router-id` command.
2. Otherwise the highest IP address on an up **loopback** interface.
3. Otherwise the highest IP address on an up physical interface.

The RID is chosen when the process starts and normally stays until the process restarts (`clear ip ospf process`) or the router reloads [8]. From IOS XE 17.13.1a a changed RID takes effect immediately and resets the adjacencies [3]. OSPFv3 on a router with no IPv4 address at all needs `router-id` set by hand. Two neighbours with the same RID can get stuck in EXSTART/EXCHANGE [5].

### 3.3.a Neighbour adjacencies

Two routers become neighbours only if these match in their Hello packets [1][4]:

- Area ID
- Subnet and mask (OSPFv2 on broadcast/point-to-point links)
- Hello and dead intervals (default 10 s / 40 s on broadcast and point-to-point [10])
- Stub area flag
- Authentication (outside this exam topic)
- Plus: unique router IDs, and the interface must not be passive

The **MTU** is not in the Hello, but it is checked in the DBD exchange: a mismatch leaves the neighbours stuck in **EXSTART/EXCHANGE** [5].

Neighbour states [1]:

| State | Meaning |
|---|---|
| Down | No Hello heard |
| Init | Hello received, but it does not list my router ID yet |
| 2-Way | Each sees the other in its Hello. **Final state between two DROTHERs** on a broadcast link [9] |
| ExStart | Deciding who leads the database exchange (needs matching MTU) |
| Exchange | Sending DBD summaries of the LSDB |
| Loading | Requesting the LSAs that are missing |
| Full | Databases synchronised: adjacency complete |

### 3.3.b and 3.3.c Network types

| | Broadcast | Point-to-point |
|---|---|---|
| Default on | Ethernet | Serial (HDLC/PPP), tunnels |
| DR/BDR election | Yes | No |
| Hello / dead | 10 / 40 s | 10 / 40 s |
| Neighbours per link | Many | Exactly one |
| Set with | `ip ospf network broadcast` | `ip ospf network point-to-point` |

On an Ethernet link that joins only two routers, `ip ospf network point-to-point` skips the DR/BDR election and reaches Full faster [6]. Both ends must use the same type.

**DR/BDR election on broadcast networks.** To avoid every router forming a full adjacency with every other, one **designated router (DR)** and one **backup (BDR)** are elected; the others (**DROTHERs**) go Full only with the DR and BDR [1][3]:

1. Highest interface **priority** wins (`ip ospf priority`, 0–255, default **1** [10]). Priority **0** means never DR or BDR.
2. Tie: highest **router ID**.
3. The election is **not preemptive**: a better router joining later does not take over until the DR and BDR fail or the process is reset.

### Configuration

OSPFv2, two ways to enable it on interfaces [3]:

```text
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0/0
!
! or per interface:
interface GigabitEthernet0/0/1
 ip ospf 1 area 0
 ip ospf network point-to-point
```

The `network` command uses a **wildcard mask** (inverse mask): `0.0.0.3` matches a /30. Any interface whose address falls inside it joins OSPF in that area. **Passive interface** advertises the subnet but sends no Hellos on it (use on LANs with only hosts).

OSPFv3 for IPv6 [2][7]:

```text
ipv6 unicast-routing
router ospfv3 1
 router-id 1.1.1.1
interface GigabitEthernet0/0/1
 ipv6 address 2001:db8:12::1/64
 ospfv3 1 ipv6 area 0
! older equivalent syntax:
! ipv6 router ospf 1
! interface ... ipv6 ospf 1 area 0
```

OSPFv3 differences: enabled per interface only (no `network` command), runs over IPv6 **link-local** addresses, so neighbours and next hops appear as `fe80::` addresses [2][7].

### Verification

| Command | Shows |
|---|---|
| `show ip ospf neighbor` | Neighbour RID, priority, state (e.g. `FULL/DR`, `2WAY/DROTHER`), dead timer, address, interface |
| `show ip ospf interface [brief]` | Area, cost, network type, DR/BDR, timers, neighbour count |
| `show ip protocols` | Router ID, networks, passive interfaces |
| `show ip route ospf` | OSPF routes (`O`) with `[110/cost]` |
| `show ip ospf database` | LSDB |
| `show ospfv3 neighbor`, `show ipv6 route ospf` | OSPFv3 equivalents |

## 🧪 Lab

Planned in Packet Tracer: four routers in area 0 with one Ethernet broadcast segment (control the DR with priority) and point-to-point links; then OSPFv3 on the same topology; then fix seeded adjacency faults (timer, area, mask, duplicate RID, passive interface).

## 📖 Glossary

| Term | Meaning |
|---|---|
| LSA | Link-State Advertisement: one piece of the link-state map |
| LSDB | Link-state database: all LSAs a router holds for an area |
| SPF | Shortest Path First: Dijkstra's algorithm that computes best paths from the LSDB |
| Adjacency | A neighbour relationship that has reached Full |
| DR / BDR / DROTHER | Designated router / backup / other routers on a broadcast segment |
| Wildcard mask | Inverse of a subnet mask: 0 bits must match, 1 bits are ignored |
| Passive interface | Interface whose network is advertised but where no Hellos are sent |

## 🔗 Sources

1. IETF, RFC 2328 *OSPF Version 2*, section 9.4 "Electing the Designated Router", section 10.1 "Neighbor states", section 10.5 "Receiving Hello Packets": <https://datatracker.ietf.org/doc/html/rfc2328#section-10.1>
2. IETF, RFC 5340 *OSPF for IPv6*, section 2 "Differences from OSPF for IPv4": <https://datatracker.ietf.org/doc/html/rfc5340#section-2>
3. Cisco, *IP Routing Configuration Guide, IOS XE 17.x*, chapter "Configuring OSPF", sections "Forcing the Router ID Choice with a Loopback Interface", "Configuring OSPF Interface Parameters" (priority, cost, timers) and "Configuring OSPF over Different Physical Networks": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iro-cfg-0.html>
4. Cisco, *Nexus 7000 OSPF Adjacency Issues Troubleshoot*, section "OSPF Neighbor Stuck in the Initialization (INIT) State": <https://www.cisco.com/c/en/us/support/docs/switches/nexus-7000-series-switches/116422-technote-ospf-00.html>
5. Cisco, *Troubleshoot OSPF Neighbors Stuck in Exstart/Exchange State* (Document 13684), section "Neighbors Stuck in Exstart/Exchange State" (MTU mismatch, same router ID): <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13684-12.html>
6. Cisco, *Programmable Fabric with VXLAN BGP EVPN Configuration Guide*, chapter "IP Fabric Underlay", section "OSPF Underlay IP Network" (point-to-point network type avoids the DR/BDR election): <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/pf/configuration/guide/b-pf-configuration/IP-Fabric-Underlay-Options.html>
7. Cisco, *IP Routing Configuration Guide, IOS XE 17.x*, chapter "OSPFv3 Address Families", sections "Enabling OSPFv3 on an Interface" and configuration examples: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_ip6-route-ospfv3-add-fam-xe.html>
8. Cisco, *Troubleshooting Duplicate Router IDs with OSPF* (Document 23862), section "Router ID": <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/23862-duplicate-router-id-ospf.html>
9. Cisco, *Understand OSPF Neighbor States* (Document 13685), section "2-Way": <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13685-13.html>
10. Cisco, *IP Routing Configuration Guide, IOS XE 17.14.x (Catalyst 9300)*, chapter "Configuring OSPF", section "Default OSPF Configuration" (priority 1, hello 10 s, dead 4 × hello): <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-14/configuration_guide/rtng/b_1714_rtng_9300_cg/configuring_ospf.html>
