# 2.2 Edge Port Attributes

**Exam topic:** Configure Layer 2 switch port attributes for edge-host connectivity (VLAN, PoE, port channel, and LACP) for (a) desktop, printer, and IoT appliances, (b) wireless access points (standalone and controller based), (c) Voice over IP phone, (d) virtualized hosts, (e) network appliances.

**Domain:** 2.0 Switching and Network Access (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

An "edge port" is a switch port where an end device plugs in, not another switch. Each kind of device needs the port set up a little differently: a PC needs one VLAN, an IP phone needs a voice VLAN and power, an access point may need a trunk and power, and a server with many virtual machines needs a trunk and often several bundled links. Getting these few settings right is most of a switch engineer's daily work.

## 📚 Theory

### Building blocks

| Attribute | Command | Purpose |
|---|---|---|
| Access VLAN | `switchport mode access`, `switchport access vlan 10` | Put the device in one VLAN |
| Voice VLAN | `switchport voice vlan 110` | Second VLAN for an IP phone's voice traffic [1] |
| Trunk | `switchport mode trunk`, `switchport trunk allowed vlan ...` | Many VLANs to one device (AP, hypervisor) |
| PoE | `power inline auto` (default) / `static` / `never` | Power the device through the cable [2] |
| Port channel | `channel-group N mode active` | Bundle links to a server or appliance with LACP (see 2.1.c) [4] |
| PortFast | `spanning-tree portfast` | Skip STP listening and learning on host ports (see 2.5.c) |

### Power over Ethernet

PoE sends DC power over the data cable to a **powered device (PD)** such as a phone, AP or camera. The switch is the **power sourcing equipment (PSE)** [2].

| Standard | Name | Max power at the switch port [2] |
|---|---|---|
| IEEE 802.3af | PoE | 15.4 W |
| IEEE 802.3at | PoE+ | 30 W |
| IEEE 802.3bt Type 3 | UPOE / PoE++ | 60 W |
| IEEE 802.3bt Type 4 | UPOE+ | 90 W |

- `power inline auto` (default): the switch detects a PD and gives power if the budget allows.
- `power inline static`: power is reserved for the port in advance, even with nothing attached. Static ports are served before auto ports when the budget is short; use it for important ports [2].
- `power inline never`: no PoE on the port.
- Check with `show power inline` (per-port draw and remaining budget) [2].

### (a) Desktop, printer, IoT

One access VLAN, PortFast, and BPDU guard. IoT devices are usually placed in their own VLAN so they can be filtered from the user network; many IoT devices (cameras, sensors) also need PoE.

```text
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### (b) Wireless access points

| AP type | Switch port | Why |
|---|---|---|
| Controller-based, **local mode** | Access port in the AP management VLAN [3] | All client traffic is tunnelled to the wireless controller (WLC) inside CAPWAP, so the switch sees only one VLAN |
| Controller-based, **FlexConnect** with local switching | Trunk; native VLAN = AP management VLAN, allowed VLANs = client VLANs | Client traffic leaves the AP directly onto the local VLANs [3] |
| Standalone (autonomous) | Trunk | The AP itself maps each SSID to a VLAN |

The native VLAN set on the switch trunk must match the native VLAN the AP expects [3]. APs usually need PoE+ or more. `spanning-tree portfast trunk` makes a trunk to an AP come up quickly [3].

### (c) VoIP phone

A Cisco IP phone has a small internal switch: the PC plugs into the phone, the phone into the switch. One switch port carries two VLANs:

- **Data VLAN** (access VLAN): untagged PC traffic.
- **Voice VLAN**: phone traffic, tagged with the voice VLAN ID and a CoS priority [1].

```text
interface GigabitEthernet1/0/7
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 110
 trust device cisco-phone
 spanning-tree portfast
 power inline auto
```

The switch tells the phone its voice VLAN through **CDP** (or LLDP-MED), so CDP must be enabled on the port. Configuring a voice VLAN turns PortFast on automatically. The voice VLAN must exist on the switch [1]. `show interfaces Gi1/0/7 switchport` shows both VLANs.

### (d) Virtualized hosts

A server running a hypervisor connects its VMs to a **virtual switch** (see 1.2). The physical port facing it is usually:

- a **trunk** carrying every VLAN the VMs use, with only those VLANs allowed;
- often two or more links in an **LACP port channel** for bandwidth and redundancy, or separate links if the hypervisor does its own teaming;
- `spanning-tree portfast trunk`, because the host does not bridge loops into the network.

### (e) Network appliances

Firewalls, load balancers and wireless controllers connect with a trunk (one subinterface per VLAN on the appliance) or a routed link, and usually a port channel to two links for redundancy. The appliance's vendor documentation decides whether LACP or static `on` mode is used.

## 🧪 Lab

Planned in Packet Tracer: one access switch with a PC, a printer, an IP phone with a PC behind it, an AP and a server, each port configured for its device and verified.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Edge port | A switch port facing an end device, not another switch |
| PoE / PSE / PD | Power over Ethernet / the device giving power (switch) / the device receiving it |
| Voice VLAN | VLAN used only for IP phone traffic so it can be prioritised |
| CoS | Class of Service: a 3-bit priority value in the 802.1Q tag |
| CAPWAP | Control And Provisioning of Wireless Access Points: the tunnel between an AP and its controller |
| WLC | Wireless LAN Controller: manages many APs centrally |
| FlexConnect | Cisco AP mode that can switch client traffic locally instead of tunnelling it to the WLC |
| LLDP-MED | LLDP extension for media endpoints such as phones (see 2.3) |

## 🔗 Sources

1. Cisco, *VLAN Configuration Guide, IOS XE 17.13.x (Catalyst 9300)*, chapter "Configuring Voice VLANs", sections "Information About Voice VLAN", "Cisco IP Phone Voice Traffic" and "Configuring Cisco IP Phone Voice Traffic": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-13/configuration_guide/vlan/b_1713_vlan_9300_cg/configuring_voice_vlans.html>
2. Cisco, *Interface and Hardware Components Configuration Guide, IOS XE 17.3.x (Catalyst 9300)*, chapter "Configuring Power over Ethernet", sections "Information About Power over Ethernet", "Power Management Modes" and "Configuring a Power Management Mode on a PoE Port": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-3/configuration_guide/int_hw/b_173_int_and_hw_9300_cg/configuring_poe.html>
3. Cisco, *Cisco Catalyst 9800 Series Configuration Best Practices*, sections "Use PortFast on AP switch ports", "Prune VLANs for FlexConnect mode AP switch ports" and the FlexConnect native VLAN example: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/technical-reference/c9800-best-practices.html>
4. Cisco, *Layer 2 Configuration Guide, IOS XE 17.16.x (Catalyst 9300)*, chapter "Configuring EtherChannels", section "Link Aggregation Control Protocol Modes": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-16/configuration_guide/lyr2/b_1716_lyr2_9300_cg/configuring_etherchannels.html>
