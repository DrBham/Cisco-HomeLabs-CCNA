# 1.7 DHCPv4 Client, Server and Relay

**Exam topic:** Troubleshoot DHCPv4 client, server, and relay on IOS devices.

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

DHCP hands out IP settings automatically, so nobody has to type an address, mask, gateway and DNS server on every PC. A client with no address shouts a broadcast asking for one, a server answers with an offer, and after two more messages the client may use the address for a set time (the lease). Broadcasts do not cross routers, so when the server sits in another subnet the router must relay the request to it.

## 📚 Theory

### The four messages (DORA)

```mermaid
sequenceDiagram
  participant C as Client (no address)
  participant S as DHCP server
  C->>S: DHCPDISCOVER (broadcast, src 0.0.0.0, dst 255.255.255.255)
  S->>C: DHCPOFFER (offered address + options)
  C->>S: DHCPREQUEST (broadcast: "I take this offer")
  S->>C: DHCPACK (lease confirmed)
```

DHCP runs over UDP: the server listens on port **67**, the client on port **68** [1]. Other messages: **DHCPNAK** (server refuses a request, for example after the client moved subnet), **DHCPDECLINE** (client found the address already in use), **DHCPRELEASE** (client gives the address back) [1].

**Lease and renewal.** At 50% of the lease time (T1) the client asks its server directly to renew; at 87.5% (T2) it broadcasts to any server [1].

### IOS as a DHCP server

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
 domain-name lab.local
 lease 1
```

- `ip dhcp excluded-address` keeps addresses out of the pool, for routers, servers and printers with static addresses. The router's own interface address is excluded automatically [2].
- `network` sets the subnet the pool serves; `default-router` and `dns-server` take up to eight addresses each, in order of preference. The default router must be on the client's subnet [2].
- The server checks an address with a ping before offering it; if something answers, the address is marked as a conflict and skipped [2].

### IOS as a DHCP relay agent

When clients and server are in different subnets, configure the relay on the router interface that **receives** the client broadcast (the clients' gateway) [3]:

```text
interface GigabitEthernet0/0/1
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 10.0.0.5
```

The router turns the broadcast into a unicast to `10.0.0.5` and writes its own interface address into the **giaddr** field. The server uses giaddr to choose the right pool, and sends the reply back to the relay [1][3]. Several `ip helper-address` lines can point to several servers [3].

### IOS as a DHCP client

```text
interface GigabitEthernet0/0/0
 ip address dhcp
```

Common on the Internet-facing interface of a small-office router. A default route from the DHCP gateway is installed automatically.

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| Client has `169.254.x.x` | No offer received: server down, no `ip helper-address`, VLAN or trunk problem, ACL blocking UDP 67/68 |
| Clients in one VLAN get addresses, another VLAN does not | Missing helper address on that VLAN's SVI or subinterface, or no pool for that subnet |
| Client gets an address from the wrong subnet | Pool `network` statement wrong, or giaddr points to another pool |
| Pool runs out | Pool too small, or long leases; check `show ip dhcp pool` |
| Address conflicts logged | A static device inside the pool range: add it to `excluded-address` |

Useful commands [2][4]:

| Command | Shows |
|---|---|
| `show ip dhcp binding` | Addresses leased and to which client |
| `show ip dhcp pool` | Pool size, leased count, next address |
| `show ip dhcp conflict` | Addresses found in use by someone else |
| `show ip dhcp server statistics` | Count of each DHCP message type |
| `debug ip dhcp server events` / `packet` | Live DHCP messages |
| `clear ip dhcp binding *`, `clear ip dhcp conflict *` | Reset bindings or conflicts |

## 🧪 Lab

Planned in Packet Tracer: a router as DHCP server for two VLANs, a central server reached through `ip helper-address`, and fixing a client stuck on `169.254.x.x`.

## 📖 Glossary

| Term | Meaning |
|---|---|
| DORA | Discover, Offer, Request, Acknowledge: the four messages that give a client an address |
| Lease | How long the client may use the address |
| Pool | The range of addresses a DHCP server hands out, plus options |
| Option | Extra setting sent with the address: gateway (option 3), DNS server (option 6), domain name (option 15) |
| Relay agent | A router that forwards DHCP broadcasts to a server in another subnet |
| giaddr | "Gateway IP address" field the relay fills in so the server knows the client's subnet |

## 🔗 Sources

1. IETF, RFC 2131 *Dynamic Host Configuration Protocol*, section 3.1 "Client-server interaction - allocating a network address" and section 4.4.5 "Reacquisition and expiration" (T1/T2): <https://datatracker.ietf.org/doc/html/rfc2131#section-3.1>
2. Cisco, *IP Addressing Configuration Guide, IOS XE 17.x*, chapter "Configuring the Cisco IOS XE DHCP Server", sections "Excluding IP Addresses", "Configuring a DHCP Database Agent or Disabling Conflict Logging", "Configuring a DHCP Address Pool": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-dhcp-server-xe.html>
3. Cisco, *IP Addressing: DHCP Configuration Guide, IOS XE Gibraltar 16.12.x*, chapter "Configuring the Cisco IOS XE DHCP Relay Agent", sections "DHCP Relay Agent Overview" and "Specifying the Packet Forwarding Address": <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/xe-16-12/dhcp-xe-16-12-book/dhcp-relay-agent-xe.html>
4. Cisco, *Operate a Robust IOS XE DHCP Server*, sections on configuration and verification: <https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/226237-operate-a-robust-ios-xe-dhcp-server.html>
