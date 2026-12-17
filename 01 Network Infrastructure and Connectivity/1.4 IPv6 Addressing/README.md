# 1.4 IPv6 Addressing

**Exam topic:** Troubleshoot IPv6 address configuration, assignment, and prefix sizing (unicast and modified EUI 64).

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

IPv6 addresses are 128 bits long, four times IPv4, so there are enough for every device without NAT. An address has two halves: a network prefix (usually the first 64 bits) and an interface ID (the last 64 bits). Every IPv6 interface also gives itself a link-local address that only works on its own cable or VLAN. Troubleshooting IPv6 mostly means checking that the prefix, the prefix length and the interface ID are what you expect.

## 📚 Theory

### Writing an IPv6 address

An address is written as eight groups of four hexadecimal digits separated by colons [1]:

`2001:0db8:0000:0000:0000:ff00:0042:8329`

Two rules shorten it [2]:

1. Drop leading zeros in each group: `2001:db8:0:0:0:ff00:42:8329`.
2. Replace **one** run of all-zero groups with `::`: `2001:db8::ff00:42:8329`. `::` may appear only once, otherwise the address is ambiguous. If there are two equal runs, shorten the first; always shorten the longest run.

The prefix length is written like CIDR: `2001:db8:acad:1::/64`.

### Unicast address types

| Type | Prefix | Scope and use |
|---|---|---|
| Global unicast (GUA) | `2000::/3` (today mostly starts with 2 or 3) | Routable on the Internet, like a public IPv4 address [1] |
| Unique local (ULA) | `fc00::/7`, used as `fd00::/8` | Private use inside a site, like RFC 1918 [3] |
| Link-local (LLA) | `fe80::/10` | Valid only on one link; never routed. Every IPv6 interface has one [1] |
| Loopback | `::1/128` | The host itself |
| Unspecified | `::/128` | "No address yet", used as a source during address setup |

Multicast (`ff00::/8`) replaces broadcast. Common groups: `ff02::1` all nodes, `ff02::2` all routers [1].

### Prefix sizing

| Prefix | Typical use |
|---|---|
| /48 | One site from a provider |
| /56 | A small site or home |
| /64 | One LAN or VLAN. Needed for SLAAC and EUI-64 [1][4] |
| /127 | A router-to-router point-to-point link [5] |
| /128 | A single address (loopback, host route) |

A /48 gives 16 bits for subnets (65,536 /64 networks). Subnetting IPv6 is usually done on a nibble (4-bit, one hex digit) boundary so the subnet number is easy to read.

### Modified EUI-64

EUI-64 builds the 64-bit interface ID from the 48-bit MAC address [6]:

1. Split the MAC in half: `00-1A-2B` | `3C-4D-5E`.
2. Insert `FF-FE` in the middle: `00-1A-2B-FF-FE-3C-4D-5E`.
3. Flip the 7th bit of the first byte (the universal/local bit): `00` = `0000 0000` becomes `0000 0010` = `02`.
4. Result: `021a:2bff:fe3c:4d5e`.

With prefix `2001:db8:acad:1::/64` the address becomes `2001:db8:acad:1:21a:2bff:fe3c:4d5e`. Seeing `ff:fe` in the middle of an interface ID tells you it was built with EUI-64.

### How a host gets an IPv6 address

| Method | How it works |
|---|---|
| Static | Typed by hand |
| SLAAC | The router sends Router Advertisements (RA) with the /64 prefix; the host makes its own interface ID [4] |
| Stateless DHCPv6 | SLAAC for the address, DHCPv6 for extra settings such as DNS |
| Stateful DHCPv6 | A DHCPv6 server assigns the address, like DHCP for IPv4 |

### Configuring on IOS

```text
ipv6 unicast-routing
interface GigabitEthernet0/0/0
 ipv6 address 2001:db8:acad:1::1/64
 ipv6 address fe80::1 link-local
interface GigabitEthernet0/0/1
 ipv6 address 2001:db8:acad:2::/64 eui-64
```

`ipv6 unicast-routing` lets the router forward IPv6 and send Router Advertisements. `eui-64` takes only the 64-bit prefix and fills in the interface ID. `link-local` replaces the automatic link-local address [7].

### Troubleshooting checklist

| Symptom | Likely cause |
|---|---|
| Hosts have only an `fe80::` address | No RA: `ipv6 unicast-routing` missing on the router, or no global address on its interface |
| Router cannot forward IPv6 | `ipv6 unicast-routing` missing |
| SLAAC does not work | Prefix is not /64 |
| Two routers on a link cannot ping each other's link-local | Ping to a link-local needs the outgoing interface: `ping fe80::2` asks for it |

Commands: `show ipv6 interface brief`, `show ipv6 interface <id>`, `show ipv6 route`, `show ipv6 neighbors`.

## 🧪 Lab

Planned in Packet Tracer: static, EUI-64 and SLAAC addressing on two LANs, and finding the EUI-64 interface ID by hand.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Hexadecimal | Base-16 numbers using 0–9 and a–f; one hex digit = 4 bits (a nibble) |
| Interface ID | The host part of an IPv6 address, usually the last 64 bits |
| Link | One Layer 2 segment: a cable or a VLAN |
| RA | Router Advertisement: an ICMPv6 message in which a router announces the prefix and itself as gateway |
| SLAAC | Stateless Address Autoconfiguration: a host builds its own address from the RA prefix |
| U/L bit | Universal/local bit: the 7th bit of a MAC address; EUI-64 flips it |

## 🔗 Sources

1. IETF, RFC 4291 *IP Version 6 Addressing Architecture*, section 2.2 "Text Representation of Addresses", 2.4 "Address Type Identification", 2.5.6 "Link-Local IPv6 Unicast Addresses", 2.7 "Multicast Addresses": <https://datatracker.ietf.org/doc/html/rfc4291#section-2.4>
2. IETF, RFC 5952 *A Recommendation for IPv6 Address Text Representation*, section 4 "A Recommendation for IPv6 Text Representation": <https://datatracker.ietf.org/doc/html/rfc5952#section-4>
3. IETF, RFC 4193 *Unique Local IPv6 Unicast Addresses*, section 3.1 "Format": <https://datatracker.ietf.org/doc/html/rfc4193#section-3.1>
4. IETF, RFC 4862 *IPv6 Stateless Address Autoconfiguration*, section 5.5.3 "Router Advertisement Processing": <https://datatracker.ietf.org/doc/html/rfc4862#section-5.5.3>
5. IETF, RFC 6164 *Using 127-Bit IPv6 Prefixes on Inter-Router Links*, section 5 "Recommendations": <https://datatracker.ietf.org/doc/html/rfc6164#section-5>
6. IETF, RFC 4291, Appendix A "Creating Modified EUI-64 Format Interface Identifiers": <https://datatracker.ietf.org/doc/html/rfc4291#appendix-A>
7. Cisco, *IP Addressing Configuration Guide for Cisco Routing Platforms, IOS XE*, chapter "IPv6 Addressing and Basic Connectivity", sections "Configuring IPv6 Addressing and Enabling IPv6 Routing": <https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-addressing/ip-addressing/m_ip6-add-basic-conn-xe.html>
