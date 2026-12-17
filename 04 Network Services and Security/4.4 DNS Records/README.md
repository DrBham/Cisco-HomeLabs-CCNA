# 4.4 DNS Records

**Exam topic:** Diagnose issues with DNS records (A, AAAA, CNAME, MX, NS, and PTR) to support host, web application, and mail server access by name.

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer DNS server + `nslookup`)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

People use names like `www.example.com`; networks use IP addresses. DNS is the distributed phone book that turns one into the other. The phone book is made of **records**, each with a type: an address for IPv4, an address for IPv6, an alias, a mail server, a name server, or a reverse entry from address back to name. When "the website is down" but `ping` to its IP works, a wrong or missing DNS record is often the reason.

## 📚 Theory

### How a lookup works

```mermaid
sequenceDiagram
  participant C as Client (stub resolver)
  participant R as Recursive resolver
  participant Root as Root server
  participant TLD as .com server
  participant A as example.com authoritative server
  C->>R: www.example.com A?
  R->>Root: www.example.com A?
  Root-->>R: ask .com (NS referral)
  R->>TLD: www.example.com A?
  TLD-->>R: ask ns1.example.com (NS referral)
  R->>A: www.example.com A?
  A-->>R: 203.0.113.10
  R-->>C: 203.0.113.10 (cached for its TTL)
```

DNS uses **UDP port 53** for normal queries and **TCP port 53** for large answers and zone transfers [1]. Each answer carries a **TTL** (time to live) telling resolvers how many seconds they may cache it [1].

### Record types

| Type | Maps | Example | Used for |
|---|---|---|---|
| **A** | Name → IPv4 address | `www IN A 203.0.113.10` | Reaching a host or website over IPv4 [1] |
| **AAAA** | Name → IPv6 address | `www IN AAAA 2001:db8::10` | Reaching it over IPv6 [2] |
| **CNAME** | Alias → canonical (real) name | `shop IN CNAME www.example.com.` | Several names for one host; the resolver then looks up the A/AAAA of the target [1] |
| **MX** | Domain → mail server name + preference | `example.com. IN MX 10 mail.example.com.` | Where to deliver e-mail for the domain. **Lower preference number = tried first** [1][3] |
| **NS** | Zone → its authoritative name servers | `example.com. IN NS ns1.example.com.` | Delegation: which servers hold the zone [1] |
| **PTR** | IP address → name (reverse lookup) | `10.113.0.203.in-addr.arpa. IN PTR www.example.com.` | Logs, mail server checks, `traceroute` names [1] |
| SOA | Zone settings | Serial number, refresh timers | Start of authority for each zone |

Rules to remember:

- A **CNAME** cannot sit at the same name as other records, so the bare domain (`example.com`) cannot be a CNAME [4].
- An **MX** must point to a **name** that has an A/AAAA record, not to an IP address and not to a CNAME [3].
- **Reverse zones** are written backwards: IPv4 under `in-addr.arpa`, IPv6 under `ip6.arpa` nibble by nibble [1][2].

### DNS on Cisco IOS

```text
ip domain lookup                     ! on by default
ip domain name lab.local
ip name-server 8.8.8.8 1.1.1.1       ! up to six servers
ip host R2 10.0.12.2                 ! static local entry
```

`show hosts` displays cached and static entries [5]. Tip: `no ip domain lookup` stops a mistyped command at the CLI from being treated as a host name and hanging while the router tries to resolve it.

### Diagnosing with nslookup and dig

| Command | What it asks |
|---|---|
| `nslookup www.example.com` | A/AAAA via the configured DNS server |
| `nslookup -type=mx example.com` | Mail servers of the domain |
| `nslookup -type=ns example.com` | Authoritative servers |
| `nslookup 203.0.113.10` | PTR (reverse) |
| `nslookup www.example.com 8.8.8.8` | Same question to a specific server, to compare answers |
| `dig www.example.com AAAA +short` | Linux/macOS equivalent |

| Symptom | Likely record problem |
|---|---|
| Ping by IP works, by name fails for everyone | Missing or wrong A/AAAA record, or the zone's NS delegation is broken |
| Works for some users, not others | Different DNS servers or cached old answer (wait for TTL, flush cache) |
| Works over IPv4, fails on IPv6-only clients | Missing or wrong AAAA |
| Alias name fails, real name works | CNAME missing or pointing to a wrong target |
| E-mail to the domain bounces | MX missing, MX points to a name with no A record, or to a CNAME |
| `traceroute`/logs show IPs instead of names; some mail servers reject your mail | Missing PTR |
| Client gets `server failed` / timeout | DNS server unreachable: UDP/TCP 53 blocked, wrong `ip name-server` or DHCP option 6 |

## 🧪 Lab

Planned in Packet Tracer: a DNS server with A, CNAME and MX records for a web and mail server; break each record type and diagnose it from a PC with `nslookup`.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Resolver | The software that asks DNS questions: the stub on a PC, the recursive resolver at the ISP or company |
| Authoritative server | A server that holds the original records of a zone |
| Zone | The part of the DNS name space one set of servers is responsible for |
| TTL | How many seconds a record may be cached |
| FQDN | Fully qualified domain name, ending in the root dot: `www.example.com.` |
| Reverse lookup | Finding the name that belongs to an IP address |

## 🔗 Sources

1. IETF, RFC 1035 *Domain Names: Implementation and Specification*, section 3.2.2 "TYPE values", section 3.3 "Standard RRs" (CNAME, MX, NS, PTR), section 3.4.1 "A RDATA format", section 3.5 "IN-ADDR.ARPA domain" and section 4.2 "Transport": <https://datatracker.ietf.org/doc/html/rfc1035#section-3.2.2>
2. IETF, RFC 3596 *DNS Extensions to Support IP Version 6*, section 2 "New resource record definition and domain" (AAAA, ip6.arpa): <https://datatracker.ietf.org/doc/html/rfc3596#section-2>
3. IETF, RFC 5321 *Simple Mail Transfer Protocol*, section 5.1 "Locating the Target Host" (MX preference, MX must not point to an alias): <https://datatracker.ietf.org/doc/html/rfc5321#section-5.1>
4. IETF, RFC 1034 *Domain Names: Concepts and Facilities*, section 3.6.2 "Aliases and canonical names": <https://datatracker.ietf.org/doc/html/rfc1034#section-3.6.2>
5. Cisco, *IP Addressing: DNS Configuration Guide, IOS XE Gibraltar 16.10.x*, chapter "Configuring DNS", sections "Information About DNS" and "Mapping Host Names to IP Addresses": <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dns/configuration/xe-16-10/dns-xe-16-10-book/configuring_dns.html>
