# 4.3 NAT and PAT

**Exam topic:** Configure NAT/PAT on IOS XE routers.

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Private addresses (10.x, 172.16–31.x, 192.168.x) cannot travel on the Internet. Network Address Translation (NAT) on the edge router swaps a private source address for a public one on the way out and swaps it back on the way in. Port Address Translation (PAT) goes further: hundreds of inside devices share a single public address, told apart by port numbers. This is how almost every home and office reaches the Internet.

## 📚 Theory

### The four address names

| Term | Meaning | Example |
|---|---|---|
| **Inside local** | The inside host's address as seen inside (usually private) | 192.168.1.10 |
| **Inside global** | The inside host's address as seen outside (public) | 203.0.113.5 |
| **Outside global** | The outside host's real address | 8.8.8.8 |
| **Outside local** | The outside host's address as seen inside (usually the same as outside global) | 8.8.8.8 |

"Local" = how it looks from inside; "global" = how it looks from outside. "Inside/outside" = which side the host is on [1].

```mermaid
sequenceDiagram
  participant PC as PC 192.168.1.10
  participant R as R1 (NAT)
  participant S as Server 8.8.8.8
  PC->>R: src 192.168.1.10:51000 dst 8.8.8.8:53
  R->>S: src 203.0.113.5:51000 dst 8.8.8.8:53
  S->>R: src 8.8.8.8:53 dst 203.0.113.5:51000
  R->>PC: src 8.8.8.8:53 dst 192.168.1.10:51000
```

### Types of NAT

| Type | Mapping | Use |
|---|---|---|
| Static NAT | One inside local ↔ one inside global, permanent | A server that must be reachable from outside at a fixed address [1] |
| Dynamic NAT | Inside locals ↔ addresses taken from a pool, one at a time | Rare today; pool runs out |
| **PAT (NAT overload)** | Many inside locals ↔ one (or a few) inside global, distinguished by TCP/UDP port (called NAPT in RFC 3022 [3]) | Normal Internet access [1] |

### Configuration

Mark the interfaces first (required for every type) [1]:

```text
interface GigabitEthernet0/0/1
 description LAN
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
interface GigabitEthernet0/0/0
 description Internet
 ip address 203.0.113.5 255.255.255.248
 ip nat outside
```

Static NAT, a web server published on a public address:

```text
ip nat inside source static 192.168.1.20 203.0.113.6
! only one port: static PAT / port forwarding
ip nat inside source static tcp 192.168.1.20 80 203.0.113.6 80
```

Dynamic NAT with a pool:

```text
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool PUBLIC 203.0.113.2 203.0.113.4 netmask 255.255.255.248
ip nat inside source list 1 pool PUBLIC
```

PAT on the outside interface address (the usual setup):

```text
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
```

PAT with a pool: `ip nat inside source list 1 pool PUBLIC overload` [1]. The ACL only selects **which** traffic is translated; it does not filter traffic.

### Verification

| Command | Shows |
|---|---|
| `show ip nat translations` | Current table: inside global, inside local, outside local, outside global (with ports for PAT) |
| `show ip nat statistics` | Hits, misses, inside/outside interfaces, pool usage |
| `clear ip nat translation *` | Remove dynamic entries (needed before changing a NAT rule in use) |
| `debug ip nat` | Each translation as it happens |

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| No translations appear | `ip nat inside` / `outside` missing or on the wrong interfaces; ACL does not match the inside subnet |
| Some hosts work, others not | ACL wildcard too narrow |
| Dynamic NAT works for a few hosts, then stops | Pool exhausted: add `overload` |
| Outside cannot reach the inside server | No static NAT, or an ACL on the outside interface blocks it. Inbound ACLs are checked before NAT translates outside to inside [2] |
| Translations exist but no reply | No route back to the public address on the ISP side, or no default route on the NAT router |

## 🧪 Lab

Planned in Packet Tracer: a small office with PAT to a simulated ISP, plus a static NAT for an inside web server; read the translation table during pings and web requests.

## 📖 Glossary

| Term | Meaning |
|---|---|
| NAT | Network Address Translation: rewriting IP addresses as packets pass a router |
| PAT | Port Address Translation (NAT overload): many inside hosts share one public address using different ports |
| Inside / outside interface | Interfaces facing the private network / the Internet |
| Port forwarding | Static PAT: one public port mapped to one inside host and port |
| Translation table | The router's list of active mappings |

## 🔗 Sources

1. Cisco, *IP Addressing Configuration Guide, IOS XE 17.x*, chapter "Configuring NAT for IP Address Conservation", sections "Benefits of Configuring NAT for IP Address Conservation", "NAT Inside and Outside Addresses", "Types of NAT", "Overloading of Inside Global Addresses" and "Configuring Static Translation of Inside Source Addresses": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-addr-consv-xe.html>
2. Cisco, *Understand the NAT Order of Operation* (Document 6209), section "NAT Overview", order in which NAT and routing are applied inside to outside and outside to inside: <https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/6209-5.html>
3. IETF, RFC 3022 *Traditional IP Network Address Translator (Traditional NAT)*, section 2 "Overview of Traditional NAT" (basic NAT and NAPT): <https://datatracker.ietf.org/doc/html/rfc3022#section-2>
