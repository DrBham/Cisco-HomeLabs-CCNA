# 2.1 Switch-to-Switch and Switch-to-Router Connectivity

**Exam topic:** Configure network infrastructure connectivity (switch-to-switch and switch-to-router): (a) Layer 2/Layer 3 physical interfaces, (b) Layer 2 802.1Q trunk interfaces, (c) Layer 2/Layer 3 LACP port-channel/EtherChannel, (d) switch virtual interface (SVI).

**Domain:** 2.0 Switching and Network Access (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Switches and routers are joined in a few standard ways. A switch port can act as a Layer 2 port that only forwards frames inside VLANs, or as a Layer 3 routed port with its own IP address. A trunk carries many VLANs over one cable by tagging each frame with its VLAN number. Several cables can be bundled into one logical link (EtherChannel) for more bandwidth and redundancy. A switch gives a VLAN an IP address through a virtual interface (SVI), which lets it manage itself or route between VLANs.

## 📚 Theory

### 2.1.a Layer 2 and Layer 3 physical interfaces

| | Layer 2 switchport | Layer 3 routed port |
|---|---|---|
| Config | `switchport` (default on Catalyst switches) | `no switchport`, then `ip address ...` |
| Belongs to | One VLAN (access) or many VLANs (trunk) | No VLAN; it is a router interface |
| Learns | MAC addresses | Routes, ARP entries |
| Typical use | Hosts, switch-to-switch trunks | Switch-to-router or core links between Layer 3 switches |

A routed port on a multilayer switch behaves like a router interface: it does not run spanning tree for the link and forwards by IP routing [1].

```text
interface GigabitEthernet1/0/24
 no switchport
 ip address 10.0.0.1 255.255.255.252
```

### 2.1.b 802.1Q trunks

A **VLAN** (virtual LAN) is a separate broadcast domain inside a switch. An **access port** belongs to one VLAN. A **trunk port** carries many VLANs: each frame gets a 4-byte **802.1Q tag** holding a 12-bit VLAN ID [6]. VLANs 1–4094 are usable.

| Setting | Meaning |
|---|---|
| `switchport mode trunk` | Make the port a permanent trunk |
| `switchport trunk allowed vlan 10,20,30` | Carry only these VLANs. By default a trunk carries all VLANs [2] |
| `switchport trunk native vlan 99` | Frames in this VLAN cross the trunk **untagged**. Default is VLAN 1. Must match on both ends, or traffic leaks between VLANs and STP problems can follow [2] |
| `switchport nonegotiate` | Stop sending DTP frames |

**DTP** (Dynamic Trunking Protocol) is a Cisco protocol that lets two ports negotiate whether to become a trunk. Best practice is to hard-set ports as `access` or `trunk` and turn DTP off with `switchport nonegotiate` [2].

| Port A mode | Port B mode | Result |
|---|---|---|
| trunk | trunk / dynamic desirable / dynamic auto | Trunk |
| dynamic desirable | dynamic desirable / dynamic auto | Trunk |
| dynamic auto | dynamic auto | Access (neither side asks) |
| access | anything | Access |

**Router-on-a-stick.** A router with one physical link to a trunk uses one **subinterface** per VLAN [3]:

```text
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0/0.99
 encapsulation dot1Q 99 native
```

### 2.1.c EtherChannel with LACP

EtherChannel bundles up to eight active physical links into one logical **port-channel** interface. Spanning tree sees one link, so no port is blocked, and traffic is load-balanced across members by a hash of addresses [4].

**LACP** (IEEE 802.3ad, now 802.1AX) negotiates the bundle [4]:

| Side A | Side B | Bundle forms? |
|---|---|---|
| active | active | Yes |
| active | passive | Yes |
| passive | passive | No: neither side starts the negotiation |
| on | on | Yes, but with no negotiation at all (static) |
| on | active/passive | No |

`active` sends LACP packets to start negotiation; `passive` only answers [4]. **PAgP** (`desirable`/`auto`) is the older Cisco-only protocol.

All member ports must match: speed, duplex, access VLAN or trunk mode, allowed VLANs and native VLAN. A mismatched port is suspended [4][5].

Layer 2 EtherChannel (the port-channel is created by `channel-group`):

```text
interface range GigabitEthernet1/0/1 - 2
 switchport mode trunk
 channel-group 1 mode active
```

Layer 3 EtherChannel (create the port-channel first, then add members) [4]:

```text
interface Port-channel2
 no switchport
 ip address 10.0.0.5 255.255.255.252
interface range GigabitEthernet1/0/3 - 4
 no switchport
 no ip address
 channel-group 2 mode active
```

Verify with `show etherchannel summary` (flags `SU` = Layer 2 in use, `RU` = Layer 3 in use, `P` = member bundled, `s`/`I` = suspended or stand-alone) [7] and `show lacp neighbor` [5].

### 2.1.d Switch virtual interface (SVI)

An SVI is a virtual Layer 3 interface for a VLAN: `interface vlan 10`. It gives the switch an IP address in that VLAN for management, and on a multilayer switch it becomes the default gateway that routes between VLANs [1].

```text
ip routing
vlan 10
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

An SVI is **up/up** only when the VLAN exists and at least one port in that VLAN (access port, or trunk allowing it) is up and forwarding [1]. `ip routing` turns on routing between SVIs on a multilayer switch.

## 🧪 Lab

Planned in Packet Tracer: two access switches with trunks and an LACP EtherChannel to a multilayer switch, SVIs for inter-VLAN routing, and a router-on-a-stick variant.

## 📖 Glossary

| Term | Meaning |
|---|---|
| VLAN | Virtual LAN: a separate Layer 2 broadcast domain inside one switch or across switches |
| Access port | A switch port in a single VLAN, usually for an end device |
| Trunk | A link that carries many VLANs, each frame tagged with its VLAN ID |
| 802.1Q | The IEEE standard for VLAN tagging |
| Native VLAN | The one VLAN sent untagged on an 802.1Q trunk |
| DTP | Cisco protocol that negotiates trunking |
| LACP | Link Aggregation Control Protocol: the IEEE standard that negotiates EtherChannel bundles |
| Port-channel | The logical interface that represents an EtherChannel |
| SVI | Switch virtual interface: an IP interface for a whole VLAN |
| Multilayer switch | A switch that can also route (Layer 3) |

## 🔗 Sources

1. Cisco, *Interface and Hardware Components Configuration Guide, IOS XE 16.11 (Catalyst 9300)*, chapter "Configuring Interface Characteristics", sections "Switch Virtual Interfaces", "Routed Ports" and "Configuring SVI Autostate Exclude": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/16-11/configuration_guide/int_hw/b_1611_int_and_hw_9300_cg/configuring_interface_characteristics.html>
2. Cisco, *VLAN Configuration Guide, IOS XE 17.13.x (Catalyst 9300)*, chapter "Configuring VLAN Trunks", sections "Trunking Overview", "Layer 2 Interface Modes", "Allowed VLANs on a Trunk", "Restrictions for VLAN Trunks" and "Configuring the Native VLAN for Untagged Traffic": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-13/configuration_guide/vlan/b_1713_vlan_9300_cg/configuring_vlan_trunks.html>
3. Cisco, *Configure Inter VLAN Routing with the Use of an External Router* (router-on-a-stick: trunk to the router, one subinterface per VLAN, native VLAN): <https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html>
4. Cisco, *Layer 2 Configuration Guide, IOS XE 17.16.x (Catalyst 9300)*, chapter "Configuring EtherChannels", sections "Link Aggregation Control Protocol Modes", "EtherChannel Configuration Guidelines", "Configuring Layer 2 EtherChannels" and "Configuring Layer 3 EtherChannels": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-16/configuration_guide/lyr2/b_1716_lyr2_9300_cg/configuring_etherchannels.html>
5. Cisco, *Troubleshoot EtherChannels on Catalyst 9000 Switches*, sections "LACP Flags" and "Verify LACP Operation": <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9300-series-switches/220367-troubleshoot-etherchannels-on-catalyst-9.html>
6. Cisco, *Inter-Switch Link and IEEE 802.1Q Frame Format* (Document 17056), sections "IEEE 802.1Q Frame" and "VID—VLAN Identifier": <https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html>
7. Cisco, *Command Reference, IOS XE 17.13.x (Catalyst 9200)*, chapter "Layer 2/3 Commands", command "show etherchannel" (flag legend of the summary output): <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9200/software/release/17-13/command_reference/b_1713_9200_cr/layer_2_3_commands.html>
