# 1.1 Interface and Cable Issues

**Exam topic:** Diagnose interface and cable (copper and fiber) issues such as collisions, errors, mismatched duplex, speed, distance, interface, signal levels, pin out, and cable types.

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Most network problems start at the bottom: a bad cable, a cable that is too long, or two devices that disagree on how fast or in which direction to talk. A Cisco switch or router counts every damaged or unusual frame on each port. Reading those counters, and the two words that describe a port's state, tells you which of these problems you have before you touch any configuration.

## 📚 Theory

### Copper cabling

| Item | What to know |
|---|---|
| Cable | Unshielded twisted pair (UTP). 100BASE-TX and 1000BASE-T need Category 5 or higher; 10BASE-T works on Category 3 or higher [1][5] |
| Maximum length | 100 m (328 ft) for a copper Ethernet run [1][5] |
| Connector | RJ-45, 8 pins. 10/100 Mb/s Ethernet uses pins 1, 2, 3, 6 [9]; 1000BASE-T uses all four pairs [1] |
| Straight-through | Same pin order on both ends. Used between unlike devices: switch to PC, switch to router [9] |
| Crossover | Transmit pins on one end go to receive pins on the other. Used between like devices: switch to switch [9] |
| Auto-MDIX | The port detects the cable type and swaps transmit and receive itself, so either cable works. On by default on Catalyst 9300; turn off with `no mdix auto` [10] |

### Fiber cabling

| Item | Multimode fiber (MMF) | Single-mode fiber (SMF) |
|---|---|---|
| Core | Wide (50 or 62.5 µm), light takes many paths | Narrow, light takes one path |
| Typical optic | 1000BASE-SX | 1000BASE-LX/LH |
| Reach (1 Gb/s) | About 220 m on 62.5 µm fiber, 550 m on 50 µm fiber, 1 km on laser-optimized OM3/OM4 [3] | Up to 10 km [3] |
| Cost | Lower | Higher, used for long runs between buildings |

A fiber port takes a pluggable **transceiver** (SFP for 1 Gb/s, SFP+ for 10 Gb/s) that turns electrical signals into light. Both ends must use the same fiber type and a matching optic. LX/LH optics can run over multimode fiber, but 62.5 µm multimode needs a mode-conditioning patch cord [3].

**Signal levels.** Optics that support Digital Optical Monitoring report transmit and receive light power in dBm (decibel-milliwatts). `show interfaces <id> transceiver detail` prints the current value and the alarm and warning thresholds for that optic. A receive power below the low-warning value usually means a problem with the transceiver or device at the far end, or with the cable between them. A bad transmit power points to the local transceiver [4].

### Speed and duplex

- **Speed** is the bit rate: 10, 100, 1000 Mb/s and so on.
- **Half duplex**: a device either sends or receives, never both at once. Collisions are normal on a shared half-duplex segment.
- **Full duplex**: sending and receiving happen at the same time on separate pairs. Collisions cannot happen on a correct full-duplex link.

Cisco recommends auto-negotiation on both ends when both support it. If one end cannot negotiate, set speed and duplex manually on **both** ends [2]. Mixing a hard-set port with an auto port is the classic cause of a **duplex mismatch**: the auto side can detect the speed but cannot learn the duplex, so it falls back to half duplex while the other side runs full duplex [8].

Symptoms of a duplex mismatch [5][6]:

- The **half-duplex** side counts **late collisions** (collisions after the first 64 bytes of a frame).
- The **full-duplex** side counts **CRC/FCS errors** and **runts**, because the half-duplex side stops sending mid-frame when it thinks a collision happened.
- The link works but is slow, worse under heavy traffic.
- Many late collisions can put a port in **err-disabled** state [6].

### Interface counters (`show interfaces`)

| Counter | Meaning | Usual cause [5] |
|---|---|---|
| Runts | Frames shorter than 64 bytes with a bad FCS | Collisions, duplex mismatch |
| Giants | Frames longer than the maximum size | MTU mismatch, faulty NIC |
| CRC | Frame checksum (FCS) does not match the data | Bad cable, noise, duplex mismatch |
| Input errors | Total of runts, giants, CRC, frame, overrun, ignored | Read the parts to find the cause |
| Collisions | Frames retransmitted because of a collision | Normal only on half duplex |
| Late collisions | Collision after the first 64 bytes | Duplex mismatch, cable longer than allowed |
| Output errors | Frames the port could not send | Collisions on half duplex, hardware fault |

A CRC count that climbs while collisions stay near zero points to the cable or electrical noise rather than to duplex [5].

### Interface status

`show interfaces` prints two words for each port: the first is the physical layer (Layer 1), the second is the line protocol (Layer 2) [7].

| Status | Meaning | First check |
|---|---|---|
| `up / up` | Working | None |
| `administratively down / down` | The port has `shutdown` in its configuration | `no shutdown` |
| `down / down` | No physical signal | Cable, far-end port, wrong optic, speed mismatch |
| `up / down` | Signal present, Layer 2 not working | Encapsulation or keepalive mismatch (serial), err-disabled port |
| `down / down (err-disabled)` | The switch shut the port because of a fault | `show interfaces status err-disabled`, fix the cause, then `shutdown` + `no shutdown` [6] |

## 🖥️ Commands to practise

| Command | What it shows |
|---|---|
| `show interfaces <id>` | Status, speed, duplex, all error counters |
| `show interfaces status` | One line per port: status, VLAN, duplex, speed, type |
| `show interfaces counters errors` | Error counters per port in a table |
| `show interfaces <id> transceiver detail` | Optic light levels and thresholds [4] |
| `show controllers ethernet-controller <id> phy` | Auto-MDIX operational state [2] |
| `clear counters <id>` | Reset counters, then watch whether errors still grow |
| `speed`, `duplex`, `mdix auto` | Interface commands to set speed, duplex, Auto-MDIX [2][10] |

## 🧪 Lab

Planned in Packet Tracer: wrong cable types, a forced duplex mismatch, and reading the counters before and after the fix.

## 📖 Glossary

| Term | Meaning |
|---|---|
| UTP | Unshielded twisted pair: copper cable with pairs of wires twisted to cut noise |
| RJ-45 | The 8-pin plug used on copper Ethernet cables |
| MDI / MDI-X | The two pin layouts for transmit and receive; a link needs one of each |
| SFP | Small Form-factor Pluggable: a swappable transceiver module |
| dBm | Power level relative to 1 milliwatt; 0 dBm = 1 mW, −3 dBm ≈ half of that |
| FCS / CRC | Frame Check Sequence: a checksum at the end of each frame, computed with a cyclic redundancy check |
| Duplex | Whether a link sends and receives at the same time (full) or in turns (half) |
| Err-disabled | A port the switch shut down by itself after detecting a fault |

## 🔗 Sources

1. Cisco, *Catalyst 9300 Series Switches Hardware Installation Guide*, chapter "Connector and Cable Specifications", sections "Connector Specifications", "Transceiver Module Network Cables" and "Cable Pinouts": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/hardware/install/b_c9300_hig/connector-cable-specs.html>
2. Cisco, *Interface and Hardware Components Configuration Guide, IOS XE 16.11 (Catalyst 9300)*, chapter "Configuring Interface Characteristics", sections "Speed and Duplex Configuration Guidelines" and "Default Ethernet Interface Configuration": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-11/configuration_guide/int_hw/b_1611_int_and_hw_9300_cg/configuring_interface_characteristics.html>
3. Cisco, *Cisco SFP Modules for Gigabit Ethernet Applications Data Sheet*, sections on 1000BASE-SX and 1000BASE-LX/LH and the cabling specifications table: <https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/gigabit-ethernet-gbic-sfp-modules/datasheet-c78-366584.html>
4. Cisco, *Troubleshoot Fiber Links on Catalyst 9000 Series Switches*, section "Transmit/Receive Power": <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9200-switch-stack/222738-troubleshoot-fiber-links-on-catalyst-900.html>
5. Cisco, *Troubleshoot Switch Port and Interface Problems* (Document 12027), sections "Understand the Specific Port and Interface Counter Output for Cisco IOS", "Speed/Duplex, auto-negotiation, or NIC Issues" and "Ethernet and Fast Ethernet Maximum Transmission Distances": <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/12027-53.html>
6. Cisco, *Recover Errdisable Port State on Cisco IOS Platforms* (Document 69980), section "Causes of Errdisable" (late collision, duplex mismatch): <https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/69980-errdisable-recovery.html>
7. Cisco, *Troubleshooting Serial Line Problems*, table "Serial Lines: show interfaces serial Status Line Conditions": <https://www.cisco.com/c/en/us/support/docs/wan/t1-e1-t3-e3/14149-chapter15.html>
8. Cisco, *Troubleshoot Catalyst Switches to NIC Compatibility Issues* (Document 17053), section "Autonegotiation Valid Configuration Table": <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-6500-series-switches/17053-46.html>
9. Cisco, *Specifications for Ethernet 100BaseTX and 10BaseT Cables* (Document 46792), sections "Which Cable Do I Need?", "100BaseTX RJ-45 Connector" and "RJ-45 Crossover (Ethernet) Cable Pinouts": <https://www.cisco.com/c/en/us/support/docs/routers/10000-series-routers/46792-ethbase.html>
10. Cisco, *Interface and Hardware Components Configuration Guide, IOS XE 16.11 (Catalyst 9300)*, chapter "Configuring Auto-MDIX", sections "Auto-MDIX on an Interface" and "Configuring Auto-MDIX on an Interface": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-11/configuration_guide/int_hw/b_1611_int_and_hw_9300_cg/configuring_auto_mdix.html>
