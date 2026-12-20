# 2.5 Rapid PVST+ Spanning Tree

**Exam topic:** Configure operations of the Rapid Per VLAN Spanning Tree Protocol (Rapid PVST+): (a) root port, root bridge (primary/secondary), and other port names, (b) port states and roles, (c) PortFast, (d) root guard, loop guard, and BPDU guard.

**Domain:** 2.0 Switching and Network Access (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Switches are often linked in a loop on purpose, so that one broken cable does not cut anyone off. But Ethernet frames have no expiry counter, so a loop would make broadcasts circle forever and bring the network down in seconds. Spanning Tree Protocol picks one switch as the centre (the root bridge), keeps the best path from every switch to it, and blocks the extra links until they are needed. Rapid PVST+ is Cisco's fast version that runs one separate tree for each VLAN.

## 📚 Theory

### Why loops are dangerous

Without STP, a loop between switches causes [1]:

- **Broadcast storms**: one broadcast is copied out every port, endlessly.
- **MAC table instability**: the same source MAC is learned on different ports again and again.
- **Duplicate frames**: hosts receive several copies of the same unicast frame.

### The STP family

| Protocol | Standard | Trees | Convergence |
|---|---|---|---|
| STP | IEEE 802.1D | One for all VLANs | 30–50 s |
| PVST+ | Cisco | One per VLAN | 30–50 s |
| RSTP | IEEE 802.1w | One for all VLANs | A few seconds or less on point-to-point links [3] |
| **Rapid PVST+** | Cisco (RSTP per VLAN) | One per VLAN | Fast. **Default mode on Catalyst 9000** [2] |
| MST | IEEE 802.1s | Several VLANs mapped to each instance | Fast |

Switches exchange **BPDUs** (Bridge Protocol Data Units) every 2 seconds (hello time) to build the tree [1].

### 2.5.a Electing the root bridge and root ports

**Bridge ID (BID)** = priority (default **32768**) + VLAN number (the "extended system ID") + MAC address. With PVST+, VLAN 10 on a default switch has priority 32768 + 10 = 32778 [2].

1. **Root bridge**: the switch with the **lowest BID** wins. If priorities are equal, the lowest MAC address wins [2]. All its ports are designated ports.
2. **Root port (RP)**: on every other switch, the one port with the lowest **root path cost** to the root. Ties are broken by the lowest neighbour BID, then the lowest neighbour port priority (default 128) and port number [2].
3. **Designated port (DP)**: on each link, the port with the lowest cost to the root forwards for that link.
4. Every other port becomes **alternate** (or backup) and discards.

Default port costs. CCNA material uses the short method, as on older switches [1]. Catalyst 9300 on IOS XE 17 uses the long method by default [2]:

| Speed | Short method [1] | Long method [2] |
|---|---|---|
| 10 Mb/s | 100 | 2,000,000 |
| 100 Mb/s | 19 | 200,000 |
| 1 Gb/s | 4 | 20,000 |
| 10 Gb/s | not listed in [1] | 2,000 |

Do not leave the root to chance: an old switch with a low MAC address would win. Set it [2]:

```text
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20 root primary     ! sets priority 24576, or lower if needed to win
spanning-tree vlan 10,20 root secondary   ! sets priority 28672: backup root
! or directly, in steps of 4096:
spanning-tree vlan 30 priority 4096
```

### 2.5.b Port roles and states (RSTP)

RSTP separates what a port **is** (role) from what it **does** (state) [3].

| Role | Meaning | State when stable |
|---|---|---|
| Root port | Best path to the root (one per non-root switch) | Forwarding |
| Designated port | Best port on its segment towards the root | Forwarding |
| Alternate port | Backup path to the root; takes over at once if the root port fails | Discarding |
| Backup port | Backup to a designated port on the same shared segment (rare) | Discarding |
| Disabled | Port is shut down | n/a |

| RSTP state | Learns MACs? | Forwards frames? | Old 802.1D states it replaces |
|---|---|---|---|
| Discarding | No | No | Disabled, blocking, listening |
| Learning | Yes | No | Learning |
| Forwarding | Yes | Yes | Forwarding |

RSTP converges quickly by a **proposal/agreement handshake** on point-to-point (full-duplex) links instead of waiting for timers [3].

**Link types**: point-to-point (full duplex, default for switch links), shared (half duplex), and **edge** (a PortFast port to a host) [3].

### 2.5.c PortFast

A host port does not need to wait: PortFast makes it an **edge port** that goes straight to forwarding [4]. Use it only on ports to end devices, never between switches.

```text
interface GigabitEthernet1/0/5
 spanning-tree portfast
! globally on all access ports:
spanning-tree portfast default
! trunk to a server or AP:
spanning-tree portfast trunk
```

If an edge port receives a BPDU, it loses its edge status and becomes a normal STP port [3].

### 2.5.d Root guard, loop guard, BPDU guard

| Feature | Protects against | Action | Command |
|---|---|---|---|
| **BPDU guard** | Someone plugging a switch into a host port | Port goes **err-disabled** when any BPDU arrives | `spanning-tree bpduguard enable` (per port) or `spanning-tree portfast bpduguard default` (all PortFast ports) [4] |
| **Root guard** | A switch on that port becoming root | Port goes **root-inconsistent** (discarding) while superior BPDUs arrive; recovers on its own when they stop | `spanning-tree guard root` [4] |
| **Loop guard** | A unidirectional link: a blocked port stops receiving BPDUs and would wrongly start forwarding | Port goes **loop-inconsistent** (discarding) instead | `spanning-tree guard loop` or `spanning-tree loopguard default` [4] |

Root guard goes on ports where the root must never appear (distribution ports facing access switches). Loop guard goes on root and alternate ports. Root guard and loop guard cannot be on the same port [4]. An err-disabled port is recovered with `shutdown` / `no shutdown` or `errdisable recovery cause bpduguard`.

### Verification

| Command | Shows |
|---|---|
| `show spanning-tree vlan 10` | Root ID, this bridge's ID, each port's role, state, cost |
| `show spanning-tree root` | Root bridge and root port per VLAN |
| `show spanning-tree summary` | Mode, PortFast and guard defaults |
| `show spanning-tree inconsistentports` | Ports blocked by root guard or loop guard |
| `show interfaces status err-disabled` | Ports shut by BPDU guard |

## 🧪 Lab

Planned in Packet Tracer: three switches in a triangle; predict the root, root ports and blocked port on paper first, then verify; move the root with `root primary`; trigger BPDU guard and root guard.

## 📖 Glossary

| Term | Meaning |
|---|---|
| BPDU | Bridge Protocol Data Unit: the message STP switches exchange |
| Bridge ID | Priority + VLAN ID + MAC address; lowest wins the root election |
| Root path cost | Sum of port costs from a switch to the root |
| Convergence | The time until every switch agrees on the new tree after a change |
| Edge port | A port to an end device; forwards at once (PortFast) |
| Err-disabled | A port shut by the switch after a protection feature fired |

## 🔗 Sources

1. Cisco, *Software Configuration Guide, IOS 15.2(2)E (Catalyst 2960, 2960-S, 2960-SF, 2960-Plus)*, chapter "Configuring Spanning Tree Protocol", sections "Spanning Tree Protocol" (loops), "Default Spanning-Tree Configuration" (port costs, timers) and "Configuring Path Cost": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960_2960c_2960s_2960sf_2960p_cg/m_1522e_layer2_stp_2960_2960s_cg.html>
2. Cisco, *Layer 2 Configuration Guide, IOS XE 17.17.x (Catalyst 9300)*, chapter "Configuring Spanning Tree Protocol", sections "Spanning-Tree Topology and Bridge Protocol Data Units", "Bridge ID, Device Priority, and Extended System ID", "Spanning-Tree Modes and Protocols" and "Configuring the Root Device": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/lyr2/b_1717_lyr2_9300_cg/configuring_spanning_tree_protocol.html>
3. Cisco, *Understand Rapid Spanning Tree Protocol (802.1w)* (Document 24062), sections "Port States", "Port Roles", "Rapid Transition to Forwarding State" and "Edge Ports": <https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html>
4. Cisco, *Layer 2 Configuration Guide, IOS XE 17.16.x (Catalyst 9300)*, chapter "Configuring Optional Spanning-Tree Features", sections "PortFast", "Bridge Protocol Data Unit Guard", "Root Guard" and "Loop Guard": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-16/configuration_guide/lyr2/b_1716_lyr2_9300_cg/configuring_optional_spanning_tree_features.html>
