# 4.1 Local Users and AAA (TACACS+ and RADIUS)

**Exam topic:** Configure network devices with local usernames and as an AAA client (TACACS+ and RADIUS) for management.

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer, AAA server)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Who may log in to a router, and what may they do there? On one device you can keep a list of usernames and passwords on the device itself. With hundreds of devices that becomes unmanageable, so companies keep the accounts on one central server and every device asks that server. The framework for this is called AAA: Authentication (who are you), Authorization (what may you do) and Accounting (what did you do). Devices talk to the server with TACACS+ or RADIUS.

## 📚 Theory

### Local accounts and secure remote access

```text
hostname R1
ip domain name lab.local
enable secret <strong-password>
username admin privilege 15 secret <strong-password>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
line console 0
 login local
```

- `username ... secret` stores the password as a strong hash; `password` would store it in clear text or weak type 7 encoding.
- **Privilege levels** run from 0 to 15; 1 is user EXEC, 15 is full control.
- SSH needs a hostname, a domain name and an RSA key pair. `transport input ssh` refuses Telnet [1]. SSH encrypts the login and the management traffic; Telnet does not [6].

### AAA

| Part | Question | Example |
|---|---|---|
| Authentication | Who are you? | Username and password checked against a server |
| Authorization | What may you do? | This user may run `show` commands but not `configure` |
| Accounting | What did you do? | Log of logins and every command entered |

AAA is turned on with `aaa new-model`; after that, login methods are defined by **method lists** [2].

```text
aaa new-model
tacacs server ISE1
 address ipv4 10.10.10.5
 key <shared-secret>
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
aaa accounting exec default start-stop group tacacs+
line vty 0 4
 login authentication default
```

A method list is tried **in order**: `group tacacs+ local` asks the TACACS+ server first and falls back to the local user database **only if the server does not answer**. If the server answers "wrong password", the local database is not tried [2]. Always keep a local fallback account so you are not locked out when the server is down.

RADIUS is configured the same way:

```text
radius server ISE1
 address ipv4 10.10.10.5 auth-port 1812 acct-port 1813
 key <shared-secret>
aaa authentication login default group radius local
```

### TACACS+ vs RADIUS

| | TACACS+ | RADIUS |
|---|---|---|
| Standard | Cisco-developed, published as RFC 8907 [3] | Open standard, RFC 2865 / 2866 [4] |
| Transport | TCP port 49 | UDP 1812 (auth), 1813 (accounting); old ports 1645/1646 |
| Encryption | Whole packet body obfuscated | Only the password is hidden [5] |
| AAA functions | Separate: authentication, authorization and accounting are independent | Authentication and authorization combined in one reply |
| Per-command authorization | Yes | No |
| Typical use | **Device administration** (who may configure routers) | **Network access** (802.1X, Wi-Fi, VPN users) |

The device is the **AAA client** (Cisco calls it the network access server); the server (for example Cisco ISE) holds the accounts.

### Verification

| Command | Shows |
|---|---|
| `show running-config \| section aaa` | AAA configuration |
| `show tacacs`, `show aaa servers` | Server reachability and statistics |
| `test aaa group tacacs+ <user> <pass> new-code` | Test a login against the server |
| `debug aaa authentication` | Live view of each login attempt |
| `show users`, `show ssh` | Who is logged in now |

## 🧪 Lab

Planned in Packet Tracer: local users with SSH only, then a TACACS+ server (Packet Tracer AAA service) with local fallback; prove fallback by stopping the server.

## 📖 Glossary

| Term | Meaning |
|---|---|
| AAA | Authentication, Authorization, Accounting |
| Method list | Ordered list of places to check credentials |
| Privilege level | 0–15 permission level on Cisco IOS |
| Shared secret | Key that the device and AAA server both know, used to protect their messages |
| ISE | Cisco Identity Services Engine: a TACACS+ and RADIUS server |
| VTY | Virtual terminal lines: the remote (SSH/Telnet) login lines |

## 🔗 Sources

1. Cisco, *Configure SSH on Routers* (Document 4145), sections "Configure SSH on a Cisco Router Using Password Authentication", "Prevent Non-SSH Connections" and "Restrict SSH Access to a Subnet": <https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html>
2. Cisco, *Security Configuration Guide, IOS XE 17.13.x (Catalyst 9500)*, chapter "Configuring TACACS+", sections "TACACS+ Overview", "TACACS+ Operation", "Method List" and "Configuring TACACS+ Login Authentication": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9500/software/release/17-13/configuration_guide/sec/b_1713_sec_9500_cg/configuring_tacacs_.html>
3. IETF, RFC 8907 *The Terminal Access Controller Access-Control System Plus (TACACS+) Protocol*, section 3 "Technical Definitions" and section 4 "TACACS+ Packets and Sessions": <https://datatracker.ietf.org/doc/html/rfc8907#section-4>
4. IETF, RFC 2865 *Remote Authentication Dial In User Service (RADIUS)*, section 2 "Operation" and section 3 "Packet Format" (UDP port 1812): <https://datatracker.ietf.org/doc/html/rfc2865#section-3>, and RFC 2866 *RADIUS Accounting* (UDP port 1813): <https://datatracker.ietf.org/doc/html/rfc2866>
5. Cisco PSIRT, *Principles of Secure Operations*, section on centralized authentication (RADIUS encrypts only the password, TACACS+ the whole payload): <https://sec.cloudapps.cisco.com/security/center/resources/principles_secure_operations>
6. Cisco, *Harden IOS Devices* (Document 13608), section "Use Secure Protocols When Possible": <https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html>
