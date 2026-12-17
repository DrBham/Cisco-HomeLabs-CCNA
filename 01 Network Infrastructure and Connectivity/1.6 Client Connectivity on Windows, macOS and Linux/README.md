# 1.6 Client Connectivity on Windows, macOS and Linux

**Exam topic:** Troubleshoot wired and wireless client connectivity (IP configuration, network reachability, and wireless security parameters on Windows, MacOS, and Linux).

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** planned (my own laptop + Packet Tracer)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

When a user says "the network is down", the first place to look is their own computer. Check, in order: is the link up, does the computer have the right address, mask, gateway and DNS server, can it reach the gateway, can it reach a remote address, and can it resolve names. Windows, macOS and Linux show the same facts with different commands.

## 📚 Theory

### A bottom-up method

```mermaid
flowchart TD
  A["1. Link up? (cable plugged / Wi-Fi associated)"] --> B["2. IP address, mask, gateway, DNS correct?"]
  B --> C["3. Ping the default gateway"]
  C --> D["4. Ping a remote IP address"]
  D --> E["5. Resolve a name (nslookup)"]
  E --> F["6. Trace the path (tracert / traceroute)"]
```

Each step that fails points to one layer: no link is Layer 1/2, a `169.254.x.x` address means DHCP failed, gateway unreachable means the local LAN or VLAN, remote IP unreachable means routing or NAT, and a working IP with failing names means DNS.

### Commands on each operating system

| Task | Windows | macOS | Linux |
|---|---|---|---|
| Show IP settings | `ipconfig /all` [1] | `ifconfig`, `ipconfig getifaddr en0`, System Settings > Network > Details > TCP/IP [2] | `ip address show` [3] |
| Show routes / gateway | `route print` | `netstat -rn` | `ip route show` [4] |
| Renew DHCP | `ipconfig /release` then `ipconfig /renew` [1] | System Settings > Network > Details > TCP/IP > Renew DHCP Lease [2] | `sudo dhclient -r` then `sudo dhclient`, or `nmcli device reapply <if>` |
| Clear DNS cache | `ipconfig /flushdns` [1] | `sudo dscacheutil -flushcache` | `resolvectl flush-caches` (systemd-resolved) |
| Test reachability | `ping`, `tracert` | `ping`, `traceroute` | `ping`, `traceroute` / `tracepath` |
| Test DNS | `nslookup <name>` | `nslookup`, `dig` | `dig`, `nslookup` |
| Show ARP table | `arp -a` | `arp -a` | `ip neigh show` |
| Wi-Fi details | `netsh wlan show interfaces` [5] | Option-click the Wi-Fi icon | `nmcli device wifi list` [6] |

### What to look for in the output

| Field | Problem it reveals |
|---|---|
| IPv4 address `169.254.x.x` (APIPA) | No reply from a DHCP server (see 1.7) |
| Subnet mask different from the other hosts | Host disagrees about which addresses are local |
| Default gateway empty or in another subnet | Host cannot leave its own subnet |
| DNS server empty or wrong | Names fail while IP addresses work |
| "Media disconnected" (Windows) / `state DOWN` (Linux) | Cable, port or Wi-Fi association problem |
| Duplicate address warning | Another host uses the same address |

### Wireless security parameters on the client

A client can only join a WLAN when its saved profile matches the network [5][6]:

| Parameter | Must match |
|---|---|
| SSID | Exact name, case-sensitive |
| Security type | WPA2-Personal, WPA3-Personal, WPA2/WPA3-Enterprise, Open/OWE (see 1.5) |
| Encryption | AES (CCMP); TKIP-only profiles fail on modern APs |
| Key | The pre-shared key (Personal) or the user's 802.1X credentials and trust in the server certificate (Enterprise) |
| Band support | A 2.4 GHz-only adapter cannot see a 5 or 6 GHz-only SSID; 6 GHz needs a Wi-Fi 6E adapter and WPA3 |

On Windows, `netsh wlan show interfaces` shows the SSID, authentication, cipher, signal %, channel and radio type of the current connection; `netsh wlan show profiles` lists saved networks [5]. On Linux, `nmcli` shows the same information through NetworkManager [6].

## 🧪 Lab

Planned: read and change the IP settings of my own Windows laptop and a Linux VM, and in Packet Tracer fix PCs with seeded mistakes (wrong gateway, wrong mask, no DNS, wrong Wi-Fi key).

## 📖 Glossary

| Term | Meaning |
|---|---|
| APIPA | Automatic Private IP Addressing: the 169.254.x.x address Windows and macOS give themselves when DHCP fails |
| DHCP lease | The time a client may keep an address before renewing it |
| DNS | Domain Name System: turns names into IP addresses (see 4.4) |
| ARP | Address Resolution Protocol: finds the MAC address that belongs to an IPv4 address |
| NetworkManager / `nmcli` | The common network service on Linux desktops and its command-line tool |
| Profile | A saved Wi-Fi network on a client: SSID, security type and key |

## 🔗 Sources

1. Microsoft Learn, *ipconfig* command reference, "Parameters" table (`/all`, `/release`, `/renew`, `/flushdns`): <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig>
2. Apple Support, *Renew your IP address from the DHCP server on Mac* (macOS User Guide): <https://support.apple.com/guide/mac-help/renew-ip-address-dhcp-server-mac-mchlp1545/mac>, and *Change TCP/IP settings on Mac*: <https://support.apple.com/guide/mac-help/change-tcpip-settings-on-mac-mh14129/mac>
3. Linux man-pages, *ip-address(8)*, section "ip address show - look at protocol addresses": <https://man7.org/linux/man-pages/man8/ip-address.8.html>
4. Linux man-pages, *ip-route(8)*, section "ip route show - list routes": <https://man7.org/linux/man-pages/man8/ip-route.8.html>
5. Microsoft Learn, *Netsh commands for Wireless Local Area Network (WLAN)*, section "show": <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan>
6. NetworkManager project, *nmcli manual page*, section "Device Management Commands" (`device wifi list`, `device wifi connect`): <https://networkmanager.dev/docs/api/latest/nmcli.html>
