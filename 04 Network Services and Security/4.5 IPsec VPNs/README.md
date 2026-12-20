# 4.5 IPsec VPNs

**Exam topic:** Describe IPsec remote access and site-to-site VPNs (protocols and transport modes).

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** none required (describe-level topic); optional site-to-site demo in Packet Tracer

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

A VPN (virtual private network) builds a private, encrypted path across a public network like the Internet. A **site-to-site** VPN joins two offices' routers or firewalls so whole networks talk as if wired together. A **remote access** VPN lets one user's laptop join the company network from home. IPsec is a suite of protocols that provides this protection: it checks that packets really come from the other end, that nobody changed them, and that nobody can read them.

## 📚 Theory

### What IPsec provides

| Service | Meaning |
|---|---|
| Confidentiality | Encryption, so data cannot be read (e.g. AES) |
| Integrity | A hash (e.g. SHA-256) proves the packet was not changed |
| Authentication | Peers prove who they are (pre-shared key or certificates) |
| Anti-replay | Sequence numbers stop old packets being sent again |

### The protocols

| Protocol | Role | Details |
|---|---|---|
| **IKE** (Internet Key Exchange) | Negotiates algorithms, authenticates the peers, creates keys | UDP 500; UDP 4500 when NAT is in the path (NAT traversal). IKEv2 is current [1] |
| **ESP** (Encapsulating Security Payload) | Protects the data | IP protocol 50. Encryption **and** integrity, anti-replay [3] |
| **AH** (Authentication Header) | Protects the data | IP protocol 51. Integrity only, **no encryption** [2][6]. It does not work through NAT, because it protects the outer IP addresses [7]. Rarely used |

IKE runs in two steps: first an IKE security association (SA) protects the negotiation itself, then **child SAs** (IPsec SAs) are created for the data [1]. Each SA covers one direction, so two-way traffic needs a pair [4].

### Tunnel mode vs transport mode

| | Tunnel mode | Transport mode |
|---|---|---|
| What is protected | The **whole original IP packet** | Only the **payload** of the original packet |
| New IP header | Yes: the VPN gateways' addresses | No: the original header stays |
| Typical use | **Site-to-site and remote access VPNs** (gateway to gateway, client to gateway) | Host to host, or protecting a GRE tunnel between two routers [4] |

```text
Original:        [IP hdr A→B][TCP][Data]
Transport (ESP): [IP hdr A→B][ESP hdr][TCP][Data][ESP trailer/auth]
Tunnel (ESP):    [New IP hdr GW1→GW2][ESP hdr][IP hdr A→B][TCP][Data][ESP trailer/auth]
```

In tunnel mode the original source and destination addresses (often private) are hidden inside the encrypted part [4].

### Site-to-site VPN

- Built between two **VPN gateways**: routers or firewalls at each site.
- Users at the sites need no VPN software; the gateways encrypt traffic that matches a rule (an ACL called "interesting traffic", or everything routed into a tunnel interface).
- Common designs: crypto-map IPsec, **IPsec VTI** (a routable tunnel interface), GRE over IPsec (carries multicast, so routing protocols work), and DMVPN for many branches.

### Remote access VPN

- Built between **client software** on a user device and a VPN head-end (usually a firewall).
- Cisco's client is **Cisco Secure Client** (formerly AnyConnect). It connects with **IKEv2/IPsec** or with **TLS/DTLS** ("SSL VPN") [5].
- The user is usually authenticated against a RADIUS or LDAP server (see 4.1), often with multi-factor authentication.
- **Split tunnelling** decides whether all traffic or only company traffic goes through the tunnel.

| | Site-to-site | Remote access |
|---|---|---|
| Ends | Gateway ↔ gateway | Client software ↔ gateway |
| Who starts it | Gateways, permanently or on traffic | The user |
| Protects | Whole networks | One device |
| Typical protocols | IKEv2 + ESP tunnel mode | IKEv2 + ESP, or TLS/DTLS |

## 🧪 Lab

Optional in Packet Tracer: a site-to-site IPsec tunnel between two routers, verified with `show crypto isakmp sa` and `show crypto ipsec sa`.

## 📖 Glossary

| Term | Meaning |
|---|---|
| VPN | Virtual private network: a private, protected path over a shared network |
| SA | Security association: an agreed set of keys and algorithms for one direction of traffic |
| IKE | Internet Key Exchange: negotiates and authenticates IPsec SAs |
| ESP / AH | IPsec data protocols: ESP encrypts and authenticates, AH only authenticates |
| NAT-T | NAT traversal: wrapping ESP in UDP 4500 so it passes through NAT |
| Split tunnelling | Sending only some traffic through the VPN |
| TLS / DTLS | Transport Layer Security / its datagram version, the protocols behind HTTPS and SSL VPNs |

## 🔗 Sources

1. IETF, RFC 7296 *Internet Key Exchange Protocol Version 2 (IKEv2)*, section 1 "Introduction" and section 1.1.1 "Security Gateway to Security Gateway in Tunnel Mode": <https://datatracker.ietf.org/doc/html/rfc7296#section-1.1.1>
2. Cisco, *Introduction to Cisco IPsec Technology* (VPN Solutions Center guide), sections "Transport Mode and Tunnel Mode", "The Encapsulating Security Payload (ESP)", "The Authentication Header (AH)" and "Internet Key Exchange Security (IKE) Protocol": <https://www.cisco.com/c/en/us/td/docs/net_mgmt/vpn_solutions_center/2-0/ip_security/provisioning/guide/IPsecPG1.html>
3. IETF, RFC 4303 *IP Encapsulating Security Payload (ESP)*, section 1 "Introduction" and section 2 "Encapsulating Security Payload Packet Format": <https://datatracker.ietf.org/doc/html/rfc4303#section-2>
4. IETF, RFC 4301 *Security Architecture for the Internet Protocol*, section 4.1 "Definition and Scope" (transport and tunnel mode): <https://datatracker.ietf.org/doc/html/rfc4301#section-4.1>
5. Cisco, *Secure Firewall Management Center Device Configuration Guide 7.6*, chapter "Remote Access VPN", sections "Remote Access VPN Overview" and "Remote Access VPN Features" (Secure Client, SSL/TLS, IPsec-IKEv2): <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/secure-connections-remote-access.html>
6. IETF, RFC 4302 *IP Authentication Header*, section 2 "Authentication Header Format" (IP protocol 51, no encryption): <https://datatracker.ietf.org/doc/html/rfc4302#section-2>
7. IETF, RFC 3948 *UDP Encapsulation of IPsec ESP Packets*, section 1 "Introduction" (AH is incompatible with NAT): <https://datatracker.ietf.org/doc/html/rfc3948#section-1>
