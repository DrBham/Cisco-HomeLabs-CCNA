# 2.3 CDP and LLDP

**Exam topic:** Validate the accuracy of network documentation using CDP and LLDP.

**Domain:** 2.0 Switching and Network Access (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Network diagrams go out of date: someone moves a cable, swaps a switch, and the drawing is wrong. CDP and LLDP let every device tell its directly connected neighbours who it is, what model it is, its address, and which port the cable is plugged into. Comparing that live information with the diagram shows where the documentation is wrong.

## 📚 Theory

### What the protocols do

Both are **Layer 2 neighbour discovery** protocols. A device sends an advertisement out of each port at a fixed interval; neighbours store it until the **holdtime** runs out [1][2]. They only see devices **directly connected** at Layer 2: advertisements are not forwarded by switches or routers. Because they work at Layer 2, they work even when the neighbour has no IP address or the IP setup is wrong.

| | CDP | LLDP |
|---|---|---|
| Owner | Cisco proprietary | Open standard, IEEE 802.1AB [3] |
| Default on Cisco IOS | On, globally and on every interface [1] | Off; enable with `lldp run` [2] |
| Advertisement timer | 60 s [1] | 30 s [2] |
| Holdtime | 180 s [1] | 120 s [2] |
| Extension for phones | Built in (voice VLAN, power) | LLDP-MED |

### Information exchanged

Each advertisement carries fields (called **TLVs**, type-length-value) such as [1][2]:

- Device ID (hostname)
- Local port and the neighbour's port ID
- Platform / model and software version
- Capabilities (router, switch, phone, AP...)
- Management IP address
- Native VLAN and duplex (CDP), voice VLAN and power (CDP, LLDP-MED)

CDP also reports **native VLAN mismatch** and **duplex mismatch** messages in the log, which are useful clues for topics 1.1 and 2.1.

### Commands

| Task | CDP | LLDP |
|---|---|---|
| Enable globally | `cdp run` | `lldp run` |
| Disable on a port | `no cdp enable` | `no lldp transmit`, `no lldp receive` |
| Neighbour table | `show cdp neighbors` | `show lldp neighbors` |
| Full details (IP, version) | `show cdp neighbors detail` | `show lldp neighbors detail` |
| One neighbour | `show cdp entry <name>` | `show lldp entry <name>` |
| Timers | `cdp timer`, `cdp holdtime` | `lldp timer`, `lldp holdtime` |

Reading `show cdp neighbors`: **Local Intrfce** is your port, **Port ID** is the neighbour's port. Mixing them up is the most common mistake when checking a diagram.

### Validating documentation

1. Take the diagram and the link table (device, local port, remote device, remote port).
2. On each device, run `show cdp neighbors` or `show lldp neighbors`.
3. Compare every row: device name, local port, remote port.
4. Use `detail` to confirm the management IP and model against the inventory.
5. Fix the diagram or the cabling, whichever is wrong.

### Security

An attacker plugged into a port can use CDP and LLDP for reconnaissance and to map the network. Cisco's hardening guide says to turn both off on every interface that connects to an untrusted network [4]. Keep them on links between your own network devices and on ports with IP phones.

## 🧪 Lab

Planned in Packet Tracer: a topology with a deliberately wrong diagram; find and fix the mismatches using CDP and LLDP only.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Neighbour | A device directly connected to this one |
| TLV | Type-Length-Value: the field format used inside CDP and LLDP messages |
| Holdtime | How long a device keeps a neighbour's information without hearing from it again |
| LLDP-MED | LLDP Media Endpoint Discovery: LLDP extension for phones and other endpoints (voice VLAN, power) |

## 🔗 Sources

1. Cisco, *Network Management Configuration Guide, IOS XE Everest 16.6.x (Catalyst 9300)*, chapter "Configuring the Cisco Discovery Protocol", sections "Cisco Discovery Protocol Overview", "Default Cisco Discovery Protocol Configuration" and "Monitoring and Maintaining Cisco Discovery Protocol": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-6/configuration_guide/nmgmt/b_166_nmgmt_9300_cg/b_166_nmgmt_9300_cg_chapter_01.html>
2. Cisco, *Interface and Hardware Components Configuration Guide, IOS XE 17.16.x (Catalyst 9300)*, chapter "Configuring LLDP, LLDP-MED, and Wired Location Service", sections "LLDP", "LLDP-MED", "Default LLDP Configuration" and "Monitoring and Maintaining LLDP": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-16/configuration_guide/int_hw/b_1716_int_and_hw_9300_cg/configuring_lldp__lldp_med__and_wired_location_service.html>
3. IEEE, *802.1AB Station and Media Access Control Connectivity Discovery* (the LLDP standard, 802.1AB-2026 edition), standard page: <https://standards.ieee.org/ieee/802.1AB/11787>
4. Cisco, *Harden IOS Devices* (Document 13608), section "Disable Unused Services" (CDP and LLDP): <https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html>
