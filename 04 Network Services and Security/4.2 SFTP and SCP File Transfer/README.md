# 4.2 SFTP and SCP File Transfer

**Exam topic:** Manage device configuration and software files using secure file transfer operations with SFTP/SCP.

**Domain:** 4.0 Network Services and Security (20%) · **Status:** Baseline theory · **Lab:** planned (GNS3 or Packet Tracer, to be decided at lab time)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Engineers often copy files to and from network devices: configuration backups, new software images, certificates. The old ways (TFTP and FTP) send everything, including passwords, in clear text. SCP and SFTP do the same job inside an encrypted SSH session, so a password or configuration cannot be read on the way.

## 📚 Theory

### File transfer protocols compared

| Protocol | Transport | Security | Notes |
|---|---|---|---|
| TFTP | UDP 69 | None, no login | Simple, common in labs and for PXE boot |
| FTP | TCP 20/21 | Clear-text username and password | Legacy |
| **SCP** | SSH, TCP 22 [3] | Encrypted, authenticated | Copies whole files; no directory listing |
| **SFTP** | SSH, TCP 22 | Encrypted, authenticated | Full file-transfer protocol: list, resume, delete |

### Device file systems

`dir flash:` lists files on internal flash; `show file systems` lists all file systems (`flash:`, `nvram:`, `bootflash:`, `usbflash0:`). The running configuration lives in RAM (`system:running-config`), the startup configuration in NVRAM (`nvram:startup-config`).

### SCP: the device as server

The device runs an SCP server, and a PC with an SCP client pulls or pushes files [1]. Prerequisites: SSH working, AAA login and exec authorization, a user with privilege 15 [1].

```text
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin privilege 15 secret <password>
ip ssh version 2
ip scp server enable
```

From a PC (OpenSSH `scp`):

```text
scp admin@192.168.1.1:running-config r1-backup.cfg
scp c9300-new.bin admin@192.168.1.1:flash:c9300-new.bin
```

The device can also be the SCP client:

```text
copy running-config scp://admin@10.0.0.50/backups/r1.cfg
```

### SFTP: the device as client

On Catalyst IOS XE the device acts only as an **SFTP client**; the SFTP server role is not supported there [2].

```text
ip ssh source-interface GigabitEthernet0/0
ip sftp username backup
ip sftp password 0 <password>
copy running-config sftp://10.0.0.50/backups/r1.cfg
copy sftp://10.0.0.50/images/c9300-new.bin flash:
```

### Typical tasks

| Task | Command |
|---|---|
| Back up the config | `copy running-config scp://...` or `sftp://...` |
| Restore a config to the startup file | `copy scp://.../r1.cfg startup-config`, then reload |
| Upload a new image | `copy sftp://.../image.bin flash:` |
| Check the image is intact | `verify /md5 flash:image.bin` and compare with Cisco's published hash |
| Boot the new image | `boot system flash:image.bin`, `copy running-config startup-config`, `reload` |

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Connection refused` from the PC | `ip scp server enable` missing, or SSH not working |
| `Permission denied` | User not privilege 15 or AAA exec authorization missing [1] |
| SFTP copy times out | Wrong source interface, no route to the server, ACL blocking TCP 22 |
| File copied but `verify` hash differs | Transfer corrupted or wrong file: do not boot it |

Debug: `debug ip scp`, `debug ip sftp` [1][2].

## 🧪 Lab

Planned: back up and restore a router configuration with SCP and SFTP from a Linux or Windows host. Packet Tracer's support for these commands is limited, so this lab may run in GNS3 with an IOS XE image.

## 📖 Glossary

| Term | Meaning |
|---|---|
| SSH | Secure Shell: encrypted remote login on TCP 22 |
| SCP | Secure Copy Protocol: file copy over SSH |
| SFTP | SSH File Transfer Protocol: full file transfer over SSH |
| TFTP | Trivial File Transfer Protocol: unauthenticated, unencrypted, UDP |
| NVRAM | Non-volatile memory that holds the startup configuration |
| Flash | Storage that holds IOS images and other files |
| MD5 hash | A fingerprint of a file used to check it is unchanged |

## 🔗 Sources

1. Cisco, *Security and VPN Configuration Guide, IOS XE 17.x*, chapter "Secure Copy", sections "Prerequisites for Secure Copy", "Information About Secure Copy" and "How to Configure Secure Copy": <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-usr-ssh-sec-copy-0.html>
2. Cisco, *Security Configuration Guide, IOS XE 17.14.x (Catalyst 9400)*, chapter "Configuring SSH File Transfer Protocol", sections "Prerequisites for SSH File Transfer Protocol", "Restrictions" and "Configuring SFTP": <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9400/software/release/17-14/configuration_guide/sec/b_1714_sec_9400_cg/configuring_sftp.html>
3. IETF, RFC 4253 *The Secure Shell (SSH) Transport Layer Protocol*, section 4 "Connection Setup" (TCP port 22): <https://datatracker.ietf.org/doc/html/rfc4253#section-4>
