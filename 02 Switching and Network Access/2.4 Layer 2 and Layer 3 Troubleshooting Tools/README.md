# 2.4 Layer 2 and Layer 3 Troubleshooting Tools

**Exam topic:** Troubleshoot basic Layer 2/Layer 3 connectivity and device operations using show commands (including show logs), ping, extended ping, trace route, and packet capture output.

**Domain:** 2.0 Switching and Network Access (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer + Wireshark)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

When something does not work, a network engineer collects facts before changing anything. `show` commands reveal what a device believes (its interfaces, MAC table, routes, logs). `ping` checks whether a destination answers, `traceroute` shows the path to it hop by hop, and a packet capture shows the exact frames on the wire. Used in order from Layer 1 upward, these tools usually find the fault in minutes.

## 📚 Theory

### Show commands by layer

| Layer | Command | What it tells you |
|---|---|---|
| 1 | `show interfaces status`, `show interfaces <id>` | Link state, speed, duplex, errors (see 1.1) |
| 2 | `show vlan brief` | VLANs and their access ports |
| 2 | `show interfaces trunk` | Trunks, native VLAN, allowed and active VLANs |
| 2 | `show mac address-table [dynamic \| address <mac>]` | Which port each MAC address was learned on |
| 2 | `show spanning-tree vlan <id>` | Root bridge, port roles and states (see 2.5) |
| 2 | `show etherchannel summary` | Port-channel members and their state |
| 2/3 | `show ip arp` | IP-to-MAC mappings the router knows |
| 3 | `show ip interface brief` | IP address and status of every interface |
| 3 | `show ip route` | Routing table (see 3.1) |
| All | `show logging` | Buffered log messages: link flaps, err-disabled, duplex mismatch (see 5.6) |
| All | `show running-config` | Current configuration |

### ping

`ping` sends ICMP **echo request** packets and waits for **echo replies**. IOS prints one character per packet [1]:

| Character | Meaning |
|---|---|
| `!` | Reply received |
| `.` | Timed out, no reply |
| `U` | Destination unreachable message received |
| `Q` | Source quench (destination too busy) |
| `M` | Could not fragment |
| `?` | Unknown packet type |
| `&` | Packet lifetime exceeded |

The first ping to a new destination often shows `.!!!!`: the first packet is lost while the router resolves the next hop's MAC address with ARP [4].

### Extended ping

Type `ping` alone in privileged EXEC mode to get prompts for more options [2]:

| Option | Why change it |
|---|---|
| Source address or interface | Test the **return** path to a specific LAN, not only to the link address. A normal ping uses the outgoing interface address as its source [2] |
| Repeat count | Send hundreds of packets to catch intermittent loss |
| Datagram size + DF bit | Find the largest packet that passes without fragmentation (MTU problems) [2] |
| Timeout | Allow for slow or long-delay links |
| Record route | Shows hops on the way out **and** back [2] |

Same in one line: `ping 10.2.2.2 source Loopback0 repeat 100 size 1400 df-bit`.

### traceroute

`traceroute` sends probes with TTL 1, 2, 3 and so on. Each router that drops a probe because its TTL reached zero sends back an ICMP **time exceeded** message, revealing itself. The destination answers with **port unreachable**, which ends the trace [1]. Cisco IOS uses UDP probes; Windows `tracert` uses ICMP echo.

| Output | Meaning |
|---|---|
| `* * *` at one hop then later hops answer | That router does not send time-exceeded messages (filtered), not necessarily a fault |
| `* * *` from a hop onwards | Packets are lost after the last answering hop: look there |
| The same two addresses repeating | Routing loop |
| `!H`, `!N`, `!P` | Host, network or protocol unreachable |

Extended traceroute also accepts a source address, like extended ping [2].

### Packet capture

Capturing frames shows what actually crosses a link: VLAN tags, ARP, TCP handshakes, DHCP, routing protocol hellos.

- On a PC: **Wireshark**.
- On Catalyst 9000 / IOS XE: **Embedded Packet Capture (EPC)** with `monitor capture` [3]:

```text
monitor capture CAP interface GigabitEthernet1/0/1 both
monitor capture CAP match ipv4 any any
monitor capture CAP start
monitor capture CAP stop
show monitor capture CAP buffer brief
monitor capture CAP export flash:cap.pcap
```

The `.pcap` file opens in Wireshark. Keep a filter and a limit on every capture so it does not overload the device [3].

### A troubleshooting order

1. Define the problem: who cannot reach what, since when.
2. Layer 1: `show interfaces status`, errors, err-disabled.
3. Layer 2: VLAN membership, trunks, MAC table, STP state.
4. Layer 3: addresses, gateway, `show ip route`, `ping` the gateway then the destination.
5. Path: `traceroute` to find where it stops; check that router.
6. Proof: packet capture where the evidence is unclear.
7. Check the logs at every step.

## 🧪 Lab

Planned in Packet Tracer: a broken two-VLAN network with one fault per layer, solved only with these tools; plus a Wireshark capture of ARP, ping and traceroute.

## 📖 Glossary

| Term | Meaning |
|---|---|
| ICMP | Internet Control Message Protocol: carries ping, unreachable and time-exceeded messages |
| TTL | Time To Live: a counter in each IP packet, lowered by 1 at every router; at 0 the packet is dropped |
| MTU | Maximum Transmission Unit: the largest packet a link carries without splitting it |
| DF bit | "Don't Fragment" flag: routers must drop, not split, the packet if it is too big |
| PCAP | Packet capture file format read by Wireshark |

## 🔗 Sources

1. Cisco, *Understand the Ping and Traceroute Commands* (Document 12778), sections "Ping Command" (with the table of output characters) and "Traceroute Command": <https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-software-releases-121-mainline/12778-ping-traceroute.html>
2. Cisco, *Understand the Extended Ping and Extended Traceroute Commands* (Document 13730), sections "Extended Ping Command", "Ping Command Field Descriptions" and "Extended Traceroute Command": <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13730-ext-ping-trace.html>
3. Cisco, *Network Management Configuration Guide, IOS XE Bengaluru 17.4.x (Catalyst 9300)*, chapter "Configuring Packet Capture", sections "Information About Packet Capture" and "How to Configure Packet Capture": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-4/configuration_guide/nmgmt/b_174_nmgmt_9300_cg/configuring_packet_capture.html>
4. Cisco, *Troubleshooting Incomplete Adjacencies with CEF* (Document 17812), section "No ARP Entry" (what happens to the first ping packet): <https://www.cisco.com/c/en/us/support/docs/ip/express-forwarding-cef/17812-cef-incomp.html>
