# 1.5 Wireless Principles

**Exam topic:** Describe wireless principles: (a) band and channel selection, (b) RF characteristics, (c) security protocols, (d) cause of interference.

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** planned (Packet Tracer, wireless security settings)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

Wi-Fi sends data over radio waves in three frequency bands: 2.4, 5 and 6 GHz. Each band is split into channels, and access points that sit close together must use different channels or they slow each other down. Radio signals fade with distance and through walls, and other devices such as microwave ovens and Bluetooth can drown them out. Security protocols (WPA2 and WPA3) decide who may join and encrypt everything sent over the air.

## 📚 Theory

### 1.5.a Bands and channels

| Band | Non-overlapping 20 MHz channels | Notes |
|---|---|---|
| 2.4 GHz | 3 in the US: 1, 6, 11 [1] | Longest range, most crowded, shared with many non-Wi-Fi devices. Keep channels at 20 MHz because there are so few [2] |
| 5 GHz | Many, about 20+ depending on country [3] | Channels do not overlap. Some channels (DFS) must move away if radar is detected |
| 6 GHz | 59 × 20 MHz, none overlap [4] | Wi-Fi 6E and Wi-Fi 7 only. Requires WPA3 |

**Channel width.** Two or more 20 MHz channels can be bonded into 40, 80, 160 (or 320 in Wi-Fi 7) MHz [4]. Wider means faster for one client but fewer separate channels to plan with. Keep the same width inside one area [2][5].

**Channel planning.** Neighbouring access points (APs) use different non-overlapping channels so their coverage areas, called **cells**, do not interfere. On 2.4 GHz this means a repeating 1-6-11 pattern [1]. In Cisco controllers, **RRM** (Radio Resource Management) and **DCA** (Dynamic Channel Assignment) pick channels and power automatically.

Wi-Fi generations to recognise:

| Name | IEEE standard | Bands |
|---|---|---|
| Wi-Fi 4 | 802.11n | 2.4 and 5 GHz |
| Wi-Fi 5 | 802.11ac | 5 GHz |
| Wi-Fi 6 / 6E | 802.11ax | 2.4, 5 / adds 6 GHz |
| Wi-Fi 7 | 802.11be | 2.4, 5, 6 GHz |

### 1.5.b RF characteristics

| Term | Meaning |
|---|---|
| Frequency | Number of wave cycles per second (Hz). Higher frequency = shorter range, weaker through walls |
| Amplitude | Strength of the wave |
| dBm | Absolute power relative to 1 mW. +3 dB ≈ double power, −3 dB ≈ half, +10 dB = ten times |
| RSSI | Received Signal Strength Indicator, in dBm (a negative number; closer to 0 is stronger). Cell edges are designed at or above −67 dBm [6]; Cisco now suggests −66 dBm for newer devices [4] |
| Noise floor | Background radio energy on the channel, in dBm |
| SNR | Signal-to-noise ratio = RSSI − noise floor, in dB. Higher is better: higher data rates need a higher SNR [1] |

What happens to a radio wave on its way:

- **Free space path loss**: the signal weakens with distance even with nothing in the way [4].
- **Absorption (attenuation)**: passing through objects weakens the signal. Typical losses: drywall 3 dB, brick 10 dB, concrete 12 dB [4].
- **Reflection**: metal and coated glass bounce it, causing multipath: copies arrive at slightly different times and can distort or cancel the signal [9].
- **Refraction and diffraction**: the wave bends when it passes into another material, or around the edge of an obstacle [9].

### 1.5.c Security protocols

| Protocol | Authentication | Encryption | Status |
|---|---|---|---|
| WEP | Shared key | RC4 | Broken, never use |
| WPA | PSK or 802.1X | TKIP | Obsolete |
| WPA2-Personal | Pre-shared key (PSK) | AES-CCMP | Still common |
| WPA2-Enterprise | 802.1X with a RADIUS server | AES-CCMP | Common in companies |
| WPA3-Personal | SAE (Simultaneous Authentication of Equals) | AES-CCMP/GCMP | Resists offline password guessing; required on 6 GHz [7] |
| WPA3-Enterprise | 802.1X, optional 192-bit mode (GCMP-256) | AES | For high-security networks [7] |
| OWE (Enhanced Open) | None (open network) | Each client gets its own key through a Diffie-Hellman exchange | Encrypts guest Wi-Fi without a password [7] |

WPA3 also makes **Protected Management Frames (PMF)** mandatory, which stops attackers forging disconnect frames [7].

### 1.5.d Causes of interference

| Type | Cause |
|---|---|
| Co-channel interference (CCI) | Two APs, or an AP and its neighbour's AP, on the **same** channel must take turns to transmit |
| Adjacent-channel interference (ACI) | APs on **overlapping** channels (for example 1 and 3 on 2.4 GHz) corrupt each other's frames |
| Non-Wi-Fi interference | Microwave ovens, Bluetooth, cordless phones, video cameras [8] |
| Physical | Walls, metal shelves, elevators, water (aquariums, people) absorb or reflect the signal |
| Too many clients or too much power | APs at maximum power make large overlapping cells and hidden-node problems |

Cisco **CleanAir** uses spectrum analysis in the AP radio to identify non-Wi-Fi interferers by type (for example microwave oven, Bluetooth link, cordless phone) and can tell RRM to avoid the affected channel [8].

## 🧪 Lab

Planned in Packet Tracer: a small WLAN with WPA2-Personal, then WPA2-Enterprise against a RADIUS server.

## 📖 Glossary

| Term | Meaning |
|---|---|
| AP | Access point: bridges wireless clients to the wired network |
| SSID | Service Set Identifier: the network name clients see |
| Cell | The area an AP covers |
| DFS | Dynamic Frequency Selection: 5 GHz rule that makes an AP leave a channel when radar is detected |
| RRM / DCA | Cisco features that set AP channels and power automatically |
| PSK | Pre-shared key: one password shared by all users |
| 802.1X | Port-based authentication: each user logs in, checked by a RADIUS server |
| PMF | Protected Management Frames (802.11w) |

## 🔗 Sources

1. Cisco, *Enterprise Mobility 8.5 Design Guide*, chapter "WLAN RF Design Considerations", part "RF Basics" (channels 1, 6, 11; RSSI and SNR at the cell edge): <https://www.cisco.com/c/dam/en/us/td/docs/wireless/controller/technotes/8-5/cisco-enterprise-mobility-design-guide-8-5.pdf> (PDF)
2. Cisco, *Cisco Desk Phone 9800 Series Wireless LAN Deployment Guide*, channel width recommendations (20 MHz on 2.4 GHz, one width for all access points): <https://www.cisco.com/c/dam/en/us/td/docs/voice_ip_comm/cuipph/9800-series/guides/dp9800-wlan-deployment-guide.pdf>
3. Cisco, *Design Zone for Mobility*, chapter "VoWLAN Design Recommendations", section on 5 GHz channel planning: <https://www.cisco.com/en/US/docs/solutions/Enterprise/Mobility/emob30dg/Voice.html>
4. Cisco, *Wireless RF Reference Guide* (Catalyst 9800), sections on the 5 GHz and 6 GHz bands and "Review of RF basics": <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/technical-reference/wireless-rf-reference-guide.html>
5. Cisco, *Design Guide CX: Wireless for Large Public Networks*, section "Channels": <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/222000-design-guide-cx-wireless-for-large-pub.html>
6. Cisco, *Design Zone for Mobility*, chapter "WLAN Radio Frequency Design Considerations", on frequency, range and the −67 dBm cell edge: <https://www.cisco.com/en/US/docs/solutions/Enterprise/Mobility/emob30dg/RFDesign.html>
7. Cisco, *Catalyst 9800 Series Wireless Controller Software Configuration Guide, IOS XE 17.16.x*, chapter "Wi-Fi Protected Access 3" (SAE, OWE, WPA3-Enterprise, PMF): <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_wpa3.html>
8. Cisco, *Catalyst 9800 Series Wireless Controller Software Configuration Guide, IOS XE 17.16.x*, chapter "Cisco CleanAir", including the section "Detecting and mitigating interference": <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m-clean-air.html>
9. Cisco, *Multipath and Diversity* (Document 27147), explanation of reflection, refraction, diffraction and multipath distortion: <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wireless-lan-wlan/27147-multipath.html>
