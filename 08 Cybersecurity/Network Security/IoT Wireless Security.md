---
title: "IoT Wireless Security"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Seguridad en Redes (topic list); LoRaWAN 1.0.4 specification; NIST SP 800-121 Rev. 2 (Bluetooth)"
tags: [network-security, iot, bluetooth, lorawan]
---
## Definition
Devices of the **internet of things (IoT)**, such as sensors, locks and meters, use radio technologies of low consumption. Two frequent ones are **Bluetooth**, with short range, and **LoRaWAN**, with a range of kilometres and very little data. In industry the term is IIoT.

## Properties
### Why they are difficult
Little battery and processor, years without anyone touching them, often without a way to update, and in places where anyone can open them. In a factory they also act on the physical world, and availability comes before confidentiality ([[Information Security Properties]]).

### Comparison
| | Wi-Fi | Bluetooth | LoRaWAN |
|---|---|---|---|
| Range | tens of metres | about 10 m, up to 100 | 2 to 15 km |
| Rate | very high | about 1 to 3 Mbit/s | 0.3 to 50 kbit/s |
| Battery | days | months | years |
| Keys | password or 802.1X | pairing | AES-128, for each device |

### Bluetooth
The delicate moment is **pairing**, when the keys are agreed. Since version 4.2 (LE Secure Connections) elliptic-curve Diffie-Hellman is used ([[ECDH]]). But in the *Just Works* mode, for devices without a screen, there is no way to check who is on the other side, and someone in the middle could take part. Comparing six digits on both screens solves it.

Known failures, such as BlueBorne (2017) and KNOB (2019, which forced keys of one byte), were in implementations or in the negotiation. The defence is to update, not to leave the device visible, and to turn it off when it is not used.

### LoRaWAN
It has two layers of keys, both AES-128. The **network** key authenticates each message, so that the operator can check it. The **application** key encrypts the content from the sensor to the application, and the operator cannot read it.

| Activation | Keys |
|---|---|
| **OTAA** | session keys derived anew at each joining. Preferable |
| **ABP** | fixed keys written in the device. If the counter restarts, sequences are repeated |

The counter of messages prevents replay and acts as a nonce. In version 1.0 all the keys derive from one stored in the device, so opening a sensor compromises that sensor. If the manufacturer used the same key in all of them, it compromises them all.

### In the network
An IoT device goes on its own network, without access to the rest ([[Firewall]]), with its default password changed. Its maker's support period is part of the decision to buy it.

## Examples
**A humidity sensor in a field** sends 12 bytes every hour by LoRaWAN. What is needed is integrity (a false reading opens the irrigation) and to detect silence. Confidentiality matters little. Decision: OTAA, a different key for each sensor, an alert if a sensor is silent for three hours, and limits in the application so that no single reading can keep a valve open.

## See also
[[Wireless Network Security]], [[ECDH]], [[Symmetric Encryption]], [[Firewall]], [[Vulnerability, Threat and Risk]], [[System Hardening]], [[Denial-of-Service Attack]]
