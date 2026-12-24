---
title: "Wireless Network Security"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Seguridad en Redes; IEEE 802.11; Vanhoef and Ronen, Dragonblood (2020)"
tags: [network-security, wifi]
---
## Definition
**Wireless network security** protects networks in which the medium is the air (Wi-Fi, IEEE 802.11). Anyone within range receives the signal, so the protection that the cable gave has to be replaced by cryptography.

## Properties
### How a device joins
1. The access point announces its name (SSID) in *beacon* frames, or the device asks for it.
2. Authentication.
3. Association: the point accepts the device.
4. Exchange of keys, and encrypted data.

In **infrastructure** mode everything passes through an access point. In **ad hoc** mode the devices talk directly.

### Generations of protection
| | Year | Cipher | State |
|---|---|---|---|
| WEP | 1997 | RC4, 24-bit nonce | broken in minutes |
| WPA | 2003 | RC4 with TKIP | withdrawn, it was a patch |
| WPA2 | 2004 | AES in CCM mode | acceptable with a strong password |
| **WPA3** | 2018 | AES, with SAE exchange | recommended |

WEP is a textbook case of a repeated nonce ([[Stream Cipher]]).

### Personal and enterprise
- **Personal**: one password for everybody. If someone leaves, it should be changed on all the devices.
- **Enterprise (802.1X)**: each person has their own credentials, checked by a RADIUS server ([[AAA Protocols]]). It is removed for one without touching the rest.

### The weak point of WPA2 personal
The key comes from the password and the name of the network. Whoever records the four messages of the start can test passwords **offline**, with no limit of attempts. A random password of 8 lower-case letters is $26^8\approx2\cdot10^{11}$ options: at a million a second, 58 hours. With 15 letters it would take millions of years.

WPA3 replaces the exchange with **SAE**, a protocol in the style of [[Diffie-Hellman Key Exchange]]. Each attempt requires talking to the access point, so testing offline is impossible. It also gives forward secrecy. The first implementations leaked information through time, and were corrected.

### Other threats
- **False access point** with the same name. Protection: 802.1X with verification of the server's certificate, or a VPN.
- **Forged disconnections**, which throw devices off. Protected management frames (802.11w), mandatory in WPA3, prevent it.
- **Interference**, intentional or not. It attacks availability and cryptography cannot avoid it.

Hiding the name of the network or filtering by MAC address does not protect. Both are visible in the air.

### Range and channels
In the 2.4 GHz band only channels 1, 6 and 11 do not overlap. The 5 and 6 GHz bands have more channels and less range. Placing the points well and lowering the power also reduces what is heard from the street.

## Examples
A small office, in order of benefit: WPA3, or WPA2 with a long password, on the internal network. A **separate guest network** with access only to the internet. Cameras and other devices on their own network. The default password of the administration page changed, and WPS turned off.

## See also
[[Stream Cipher]], [[AAA Protocols]], [[Virtual Private Network (VPN)]], [[IoT Wireless Security]], [[Firewall]], [[Mobile Device Security]], [[Man-in-the-Middle Attack]], [[ARP Spoofing]]
