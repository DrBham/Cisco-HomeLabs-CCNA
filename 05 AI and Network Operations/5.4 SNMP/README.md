# 5.4 SNMP

**Exam topic:** Describe the function of SNMP in network operations.

**Domain:** 5.0 AI, and Network Operations and Management (10%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer, SNMP manager on a PC)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

SNMP lets a monitoring system ask every router and switch for its status: is the interface up, how much traffic, how hot is the CPU. Devices can also send an alert on their own when something important happens, such as a link going down. Almost every network monitoring tool uses SNMP, which is why the version you use, and how you secure it, matters.

## 📚 Theory

### Components

| Component | Role |
|---|---|
| **SNMP manager** (NMS) | The monitoring system that polls devices and receives alerts |
| **SNMP agent** | Software on the device that answers requests and sends notifications [1] |
| **MIB** | Management Information Base: the structured database of values the agent can report [1] |
| **OID** | Object identifier: the numeric address of one value in the MIB tree, e.g. `1.3.6.1.2.1.1.5.0` = sysName |

### Messages and ports

| Message | Direction | Purpose |
|---|---|---|
| Get / GetNext / GetBulk | Manager → agent | Read one value, the next value, or many values |
| Set | Manager → agent | Change a value (rarely used; risky) |
| **Trap** | Agent → manager | Unrequested alert; **not acknowledged** [1] |
| **Inform** | Agent → manager | Alert that the manager **acknowledges**; resent if no reply [1] |
| Response | Agent → manager | Answer to a Get or Set |

Agents listen on **UDP 161**; managers receive traps and informs on **UDP 162** [2].

### Versions

| Version | Security | Notes |
|---|---|---|
| SNMPv1 | Community string in clear text | Obsolete; no informs, no GetBulk [1] |
| SNMPv2c | Community string in clear text | Adds GetBulk and informs; still common |
| **SNMPv3** | Users with authentication (SHA) and encryption (AES) | Use this: `noAuthNoPriv`, `authNoPriv`, **`authPriv`** security levels [3] |

A **community string** is a shared password: read-only (`RO`) or read-write (`RW`). In v1/v2c it travels in clear text, so anyone capturing traffic can read it.

### Configuration (for reference)

```text
! SNMPv2c read-only, limited by an ACL
ip access-list standard NMS
 permit host 10.0.0.50
snmp-server community <ro-community> RO NMS
snmp-server location HQ-Rack3
snmp-server contact noc@example.com
snmp-server host 10.0.0.50 version 2c <ro-community>
snmp-server enable traps

! SNMPv3 with authentication and encryption
snmp-server group NOC v3 priv
snmp-server user nocuser NOC v3 auth sha <auth-pass> priv aes 128 <priv-pass>
snmp-server host 10.0.0.50 version 3 priv nocuser
```

To receive informs instead of traps, use `snmp-server host ... informs` [1]. Verify with `show snmp`, `show snmp user`, `show snmp host`.

### SNMP compared with newer methods

SNMP **polls** at intervals (often every 1–5 minutes), so short spikes can be missed. **Model-driven telemetry** (streaming from the device with gRPC/NETCONF) **pushes** data continuously and is used by newer platforms and AI systems (see 5.1). SNMP is still the most widely supported method.

## 🧪 Lab

Planned in Packet Tracer: configure SNMPv2c on a router and read values with the Packet Tracer MIB browser; then compare with a v3 configuration.

## 📖 Glossary

| Term | Meaning |
|---|---|
| NMS | Network management system: the software acting as SNMP manager |
| MIB / OID | Database of manageable values / the identifier of one value |
| Community string | v1/v2c shared password for SNMP access |
| Trap / inform | Unacknowledged / acknowledged alert from agent to manager |
| authPriv | SNMPv3 level with both authentication and encryption |
| Polling | The manager asking devices for data at regular intervals |

## 🔗 Sources

1. Cisco, *Network Management Configuration Guide, IOS XE 17.3.x (Catalyst 9300)*, chapter "Configuring Simple Network Management Protocol", sections "SNMP Overview", "SNMP Manager Functions", "SNMP Agent Functions", "SNMP Notifications" (traps vs informs) and "Configuring SNMP Notifications": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-3/configuration_guide/nmgmt/b_173_nmgmt_9300_cg/configuring_simple_network_management_protocol.html>
2. IETF, RFC 3417 *Transport Mappings for SNMP*, section 3.1 "Serialization" and section 3 "SNMP over UDP over IPv4" (ports 161 and 162): <https://datatracker.ietf.org/doc/html/rfc3417#section-3>
3. IETF, RFC 3414 *User-based Security Model (USM) for SNMPv3*, section 1.4 "Security Levels" / section 3 "Elements of Procedure": <https://datatracker.ietf.org/doc/html/rfc3414#section-1.4>
