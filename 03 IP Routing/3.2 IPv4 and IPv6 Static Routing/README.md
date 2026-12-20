# 3.2 IPv4 and IPv6 Static Routing

**Exam topic:** Troubleshoot IPv4 and IPv6 static routing: (a) default route, (b) network route, (c) host route, (d) floating static.

**Domain:** 3.0 IP Routing (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

A static route is a route an engineer types by hand: "to reach this network, send packets to that router". Static routes are simple and predictable, which makes them ideal for small networks, for the single exit to an Internet provider, and as a backup that only takes over when a dynamic route disappears. Their weakness is that they never adapt on their own.

## 📚 Theory

### Syntax

IPv4 [1]:

```text
ip route <prefix> <mask> {<next-hop-ip> | <exit-interface> [<next-hop-ip>]} [<distance>] [permanent] [track <n>] [name <text>]
```

IPv6 [2]:

```text
ipv6 unicast-routing
ipv6 route <prefix>/<length> {<next-hop> | <exit-interface> [<next-hop>]} [<distance>]
```

The default AD of a static route is **1** [1].

### Next hop, exit interface, or both

| Form | Example | Behaviour |
|---|---|---|
| Next hop only (recursive) | `ip route 10.2.0.0 255.255.0.0 10.0.12.2` | Router looks up 10.0.12.2 again to find the exit interface |
| Exit interface only | `ip route 10.2.0.0 255.255.0.0 Serial0/1/0` | Fine on point-to-point links. On Ethernet the router must ARP for every destination, so avoid it [3] |
| Fully specified | `ip route 10.2.0.0 255.255.0.0 Gi0/0/1 10.0.12.2` | Interface and next hop: no recursion, no proxy ARP. Recommended on multi-access links [3] |

For IPv6, a **link-local** next hop must be fully specified with the exit interface, because the same `fe80::` address can exist on every link: `ipv6 route 2001:db8:2::/64 Gi0/0/1 fe80::2` [4].

A static route is installed only while its exit interface is up, or its next hop is reachable through another route [1].

### 3.2.a Default route

Matches everything; used when no other route does (see 3.1).

```text
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ipv6 route ::/0 2001:db8:ffff::1
```

### 3.2.b Network route

A route to a whole subnet: `ip route 192.168.20.0 255.255.255.0 10.0.12.2`, or `ipv6 route 2001:db8:acad:20::/64 2001:db8:12::2`.

### 3.2.c Host route

A route to one address: mask `255.255.255.255` (/32) for IPv4, `/128` for IPv6. Used for a single server, a loopback, or to steer one destination differently from its subnet. It always wins over the subnet route by longest prefix match.

```text
ip route 192.168.20.10 255.255.255.255 10.0.13.3
ipv6 route 2001:db8:acad:20::10/128 2001:db8:13::3
```

### 3.2.d Floating static route

A backup route with a **higher AD** than the route it protects, so it stays out of the routing table until the main route disappears [1][2].

```text
! Main path: learned by OSPF (AD 110)
! Backup path through a second ISP link:
ip route 0.0.0.0 0.0.0.0 198.51.100.1 130
```

The AD must be higher than the primary's: above 1 to back up another static route, above 110 to back up OSPF. A floating route only takes over when the primary is **removed** from the table. A static primary is removed only when its interface goes down or its next hop becomes unreachable; if the far end fails but the local link stays up, the primary stays and traffic is lost. **IP SLA** with `track` can remove it in that case.

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| Route missing from `show ip route` | Exit interface down, next hop not reachable, or a lower-AD route for the same prefix exists |
| Ping works one way only | No route back: the far router needs a route to the source network too |
| Traffic loops between two routers | Each router's static route points at the other |
| Wrong path used | A more specific route exists (longest prefix match), or a typo in the mask |
| Floating route never used | AD not higher than the primary, or the primary never leaves the table |
| IPv6 static route rejected | Link-local next hop without an exit interface, or `ipv6 unicast-routing` missing |

Commands: `show ip route static`, `show ipv6 route static`, `show ip route <address>`, `show running-config | include ip route`, `traceroute`.

## 🧪 Lab

Planned in Packet Tracer: three routers with network, host and default routes in IPv4 and IPv6, then a floating default route through a second link, tested by shutting the primary link.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Recursive lookup | Looking up the next hop in the routing table again to find the exit interface |
| Fully specified route | Static route with both exit interface and next hop |
| Host route | Route to a single address (/32 or /128) |
| Floating static route | Backup static route with a higher administrative distance |
| IP SLA / track | IOS feature that tests reachability and can remove a route when the test fails |
| Proxy ARP | A router answering ARP on behalf of hosts behind it |

## 🔗 Sources

1. Cisco, *IP Routing Configuration Guide, IOS XE 17.x*, chapter "Basic IP Routing", sections "Static Routes" (default distance, and static routes with a higher distance as backup) and "Default Routes": <https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-routing/b-ip-routing/m_iri-iprouting.html>
2. Cisco, *IP Routing Configuration Guide, IOS XE 17.x*, chapter "IPv6 Routing: Static Routing", sections "Directly Attached Static Routes", "Recursive Static Routes", "Fully Specified Static Routes" and "Floating Static Routes": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_ip6-route-static-xe.html>
3. Cisco, *Configure a Next Hop IP Address for Static Routes* (Document 118263), sections "Static Route to Interface without Next Hop IP Address" and "Floating Static Route Example": <https://www.cisco.com/c/en/us/support/docs/dial-access/floating-static-route/118263-technote-nexthop-00.html>
4. Cisco, *IOS IPv6 Command Reference*, command "ipv6 route" (a link-local next hop needs an interface type and number): <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i4.html>
