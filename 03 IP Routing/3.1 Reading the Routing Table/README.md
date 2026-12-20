# 3.1 Reading the Routing Table

**Exam topic:** Interpret a routing table to identify the next hop for a packet (routing protocol, prefix/mask, administrative distance, metric, and default route).

**Domain:** 3.0 IP Routing (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

A router decides where to send each packet by looking it up in its routing table. The table lists destination networks and, for each one, where to send the packet next. When several entries match, the most specific one (the longest prefix) wins. Before a route even gets into the table, the router has already chosen between competing sources using administrative distance and then metric.

## 📚 Theory

### Anatomy of a route

```text
R1# show ip route
Codes: L - local, C - connected, S - static, O - OSPF, D - EIGRP, R - RIP, B - BGP,
       * - candidate default, IA - OSPF inter area ...
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
      10.0.0.0/8 is variably subnetted, 4 subnets, 3 masks
O        10.1.1.0/24 [110/2] via 10.0.12.2, 00:05:12, GigabitEthernet0/0/1
O        10.1.0.0/16 [110/3] via 10.0.13.3, 00:05:12, GigabitEthernet0/0/2
C        10.0.12.0/30 is directly connected, GigabitEthernet0/0/1
L        10.0.12.1/32 is directly connected, GigabitEthernet0/0/1
```

| Part | Example | Meaning |
|---|---|---|
| Route source code | `O` | Learned from OSPF |
| Prefix / mask | `10.1.1.0/24` | Destination network |
| [AD/metric] | `[110/2]` | Administrative distance 110, metric (OSPF cost) 2 |
| Next hop | `via 10.0.12.2` | Router to send the packet to |
| Age | `00:05:12` | How long ago the route was learned |
| Exit interface | `GigabitEthernet0/0/1` | Interface out of which the packet is sent |
| `C` / `L` | Connected network / local address of this router (/32) | Created by the router's own interface addresses |
| `*` | Candidate default route | Used when nothing more specific matches |

### Step 1: which route goes into the table (AD, then metric)

When different sources offer the **same prefix with the same length**, the router installs the one with the lowest **administrative distance (AD)**, a ranking of how much a source is trusted [1][2]:

| Source | Default AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP (external) | 170 |
| iBGP | 200 |
| Unknown / unreachable | 255 (never installed) |

When one protocol offers several paths to the same prefix, the lowest **metric** wins (OSPF: cost; EIGRP: composite of bandwidth and delay; RIP: hop count). Equal metrics give **equal-cost multipath (ECMP)**: both next hops are installed and traffic is shared [1].

### Step 2: which route a packet uses (longest prefix match)

For each packet, the router compares the destination address with every route and picks the one with the **longest matching prefix**, regardless of AD or metric [1].

Using the table above:

| Destination | Matching routes | Chosen | Next hop |
|---|---|---|---|
| 10.1.1.50 | /24, /16, /0 | `10.1.1.0/24` (longest) | 10.0.12.2 |
| 10.1.7.9 | /16, /0 | `10.1.0.0/16` | 10.0.13.3 |
| 8.8.8.8 | /0 only | Default route | 203.0.113.1 |

AD and metric decide **which routes exist in the table**; the longest prefix decides **which of those routes a packet uses** [1].

### Default route and gateway of last resort

`0.0.0.0/0` (IPv4) or `::/0` (IPv6) matches every address with a prefix length of 0, so it is used only when nothing else matches. IOS shows it as the **gateway of last resort** [3]. Without one, a packet with no matching route is dropped and the router may send an ICMP unreachable message.

### Commands

| Command | Use |
|---|---|
| `show ip route` | Full IPv4 table |
| `show ip route 10.1.1.50` | Which route matches this one address, with its details |
| `show ip route ospf` / `static` / `connected` | Only one source |
| `show ipv6 route` | IPv6 table |
| `show ip cef 10.1.1.50` | What the forwarding plane will actually do |

## 🧪 Lab

Planned in Packet Tracer: three routers with static and OSPF routes to overlapping prefixes; predict the next hop for a list of addresses, then prove it with `show ip route <address>` and `traceroute`.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Next hop | The neighbouring router a packet is sent to on its way |
| Administrative distance | Trust ranking of a route's source; lower is preferred |
| Metric | A protocol's own measure of path quality; lower is preferred |
| Longest prefix match | Choosing the matching route with the most network bits |
| ECMP | Equal-cost multipath: several best routes used at once |
| Gateway of last resort | The default route's next hop |
| CEF | Cisco Express Forwarding: the fast forwarding table built from the routing table |

## 🔗 Sources

1. Cisco, *Configure Route Selection for Routers* (Document 8651), sections "Build the Routing Table", "Adjust the Administrative Distance", "How Metrics Determine the Route Selection Process", "Prefix Lengths" and "Make Forwarding Decisions": <https://www.cisco.com/c/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/8651-21.html>
2. Cisco, *Understand Administrative Distance* (Document 15986), section "Default AD Values": <https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html>
3. Cisco, *Configure a Gateway of Last Resort that Uses IP Commands* (Document 16448), sections "ip route 0.0.0.0 0.0.0.0" and "ip default-network": <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/16448-default.html>
