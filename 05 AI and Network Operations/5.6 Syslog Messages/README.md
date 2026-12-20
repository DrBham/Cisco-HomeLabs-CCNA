# 5.6 Syslog Messages

**Exam topic:** Interpret syslog message content, severity levels, and facilities.

**Domain:** 5.0 AI, and Network Operations and Management (10%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer syslog server)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Network devices write a short text message every time something notable happens: a link goes down, a neighbour appears, someone logs in, a configuration changes. These are system messages, and syslog is the standard way to send them to a central server. Each message carries a severity level from 0 (the system is unusable) to 7 (debugging detail), so engineers can filter what matters and read the story of a fault in order.

## 📚 Theory

### Anatomy of a Cisco message

```text
000123: *Mar  1 10:15:42.123: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to down
```

| Part | Example | Meaning [1] |
|---|---|---|
| Sequence number | `000123:` | Shown only with `service sequence-numbers` |
| Timestamp | `*Mar  1 10:15:42.123:` | Shown with `service timestamps log datetime msec`; `*` means the clock is not synchronised (no NTP) |
| **Facility** | `LINEPROTO` | The part of the system that produced the message |
| **Severity** | `5` | 0–7, lower is more serious |
| **Mnemonic** | `UPDOWN` | Short code for the event |
| Description | `Line protocol on ... changed state to down` | Text explanation |

Format: `seq: timestamp: %FACILITY-SEVERITY-MNEMONIC: description` [1].

### Severity levels

| Level | Keyword | Meaning | Example |
|---|---|---|---|
| 0 | emergencies | System unusable | |
| 1 | alerts | Immediate action needed | Temperature limit exceeded |
| 2 | critical | Critical condition | Memory allocation failure |
| 3 | errors | Error condition | `%LINK-3-UPDOWN` interface down |
| 4 | warnings | Warning | `%DUPLEX_MISMATCH` (CDP-4) |
| 5 | notifications | Normal but significant | `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I` |
| 6 | informational | Informational | `%SEC-6-IPACCESSLOGP` ACL log |
| 7 | debugging | Debug output | `debug` commands |

Mnemonic to remember the order: "**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce cream **D**aily". The names and their order are in RFC 5424 [2].

Setting a level includes **that level and every more serious level** (lower number). `logging trap 4` sends levels 0–4 to the server [1].

### Facilities

Two meanings of "facility":

1. **The Cisco message facility**: the subsystem in the message (`LINK`, `LINEPROTO`, `OSPF`, `SYS`, `SEC`, `DHCPD`...) [1].
2. **The syslog server facility**: a field in the syslog protocol that tells the server which category the message belongs to. Values 0–23; **local0–local7** (16–23) are for local use [2]. Cisco sends with **local7** by default [1]; change it with `logging facility local5`.

### Where messages go

| Destination | Command | Default severity [1] |
|---|---|---|
| Console | `logging console <level>` | debugging (7) |
| VTY sessions (SSH) | `logging monitor <level>` + `terminal monitor` in the session | debugging (7) |
| RAM buffer | `logging buffered <size> <level>` | debugging (7); read with `show logging` |
| Syslog server | `logging host <ip>` + `logging trap <level>` | informational (6) |

Syslog uses **UDP port 514** [2].

```text
service timestamps log datetime msec
service sequence-numbers
ntp server 10.0.0.1
logging buffered 64000 informational
logging host 10.0.0.60
logging trap warnings
logging facility local6
logging console critical
line console 0
 logging synchronous
```

`logging synchronous` stops log messages from breaking up the command you are typing. Accurate time (NTP) is essential: without it, messages from different devices cannot be put in order.

### Reading a fault from logs

```text
%LINK-3-UPDOWN: Interface GigabitEthernet0/0/1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0/1, changed state to down
%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet0/0/1 from FULL to DOWN, Neighbor Down: Interface down or detached
```

Read: Layer 1 failed first (LINK, severity 3), then Layer 2 (LINEPROTO), then OSPF lost its neighbour as a result. The root cause is the physical link, not OSPF.

## 🧪 Lab

Planned in Packet Tracer: send logs from routers and switches to a syslog server, trigger events (shut an interface, change config, OSPF neighbour loss) and interpret them by severity and facility.

## 📖 Glossary

| Term | Meaning |
|---|---|
| Syslog | Standard protocol for sending log messages to a server |
| Severity | Importance of a message, 0 (worst) to 7 |
| Facility | The source category of a message (Cisco subsystem, or syslog local0–7) |
| Mnemonic | Short code naming the specific event |
| NTP | Network Time Protocol: keeps device clocks synchronised |
| Logging buffer | Messages kept in the device's RAM |

## 🔗 Sources

1. Cisco, *System Management Configuration Guide, IOS XE 17.14.x (Catalyst 9300)*, chapter "Configuring System Message Logs", sections "System Message Logging", "System Log Message Format", "Defining the Message Severity Level", "Default System Message Logging Settings" and "Logging Messages to a UNIX Syslog Daemon": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-14/configuration_guide/sys_mgmt/b_1714_sys_mgmt_9300_cg/configuring_system_message_logs.html>
2. IETF, RFC 5424 *The Syslog Protocol*, section 6.2.1 "PRI" (facility and severity tables): <https://datatracker.ietf.org/doc/html/rfc5424#section-6.2.1>, and RFC 5426 *Transmission of Syslog Messages over UDP*, section 3.3 (UDP port 514): <https://datatracker.ietf.org/doc/html/rfc5426#section-3.3>
