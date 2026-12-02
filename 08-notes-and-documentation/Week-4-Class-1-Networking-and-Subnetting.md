# Week 4, Class 1 — Networking Fundamentals and Subnetting

## Overview
This class reviewed key networking concepts from Week 3 and introduced subnetting. These concepts help explain how data moves across networks and how networks can be organised and separated.

## Network Media
- **Copper cables:** Carry data as electrical signals.
- **Fibre-optic cables:** Carry data as pulses of light.
- **Wireless:** Uses electromagnetic radio waves to transmit data.

## OSI and TCP/IP Models
The **OSI model** is a seven-layer reference model used to understand, troubleshoot, and discuss network communication.

The **TCP/IP model** is a practical four-layer model used to describe communication on the Internet.

| TCP/IP layer | Corresponding OSI layers |
|---|---|
| Application | Application, Presentation, Session |
| Transport | Transport |
| Internet | Network |
| Network Access | Data Link, Physical |

- The **Internet layer** handles IP addressing and routing.
- The **Transport layer** supports end-to-end communication. TCP provides reliable, ordered delivery; UDP does not guarantee delivery or order.

## Encapsulation and De-encapsulation
**Encapsulation** happens as data is prepared for transmission. Each layer adds relevant protocol information.

A simplified TCP/IP transmission sequence is:

1. **Data** — application information.
2. **Segment** — transport information is added (TCP or UDP).
3. **Packet** — IP addressing information is added.
4. **Frame** — link-layer information is added, including MAC addresses on Ethernet.
5. **Bits** — the frame is transmitted as physical signals.

**De-encapsulation** is the reverse process at the receiving device, where the relevant information is processed and removed layer by layer.

## Network Transmission Types
- **Unicast:** One sender communicates with one receiver.
- **Multicast:** One sender communicates with a selected group of receivers.
- **Broadcast:** One sender sends to all devices on the relevant broadcast network.

## Subnetting
A **subnet** is a smaller logical network created from a larger IP network. **Subnetting** divides a network into smaller sections.

A subnet mask identifies which bits of an IP address belong to the network portion and which belong to the host portion.

Example:
- IP address: `192.168.1.50`
- Subnet mask: `255.255.255.0`
- CIDR prefix: `/24`
- Network address: `192.168.1.0`
- Host identifier in this example: `.50`

The `/24` prefix means the first 24 bits identify the network and the remaining 8 bits identify hosts within that subnet.

## Why Subnetting Matters
Subnetting helps with:
- **Organisation:** Separating departments or device groups.
- **Performance:** Reducing the size of broadcast domains and limiting unnecessary broadcast traffic.
- **Security design:** Separating sensitive systems from less trusted devices.
- **Troubleshooting:** Making it easier to identify which network section has a problem.

A **default gateway** is usually the router interface on the local subnet. A device sends traffic to this gateway when the destination is outside its own subnet.

## Network Segmentation and Security
Example company layout:
- Guest Wi-Fi: `192.168.10.0/24`
- Employee devices: `192.168.20.0/24`
- Finance servers: `192.168.30.0/24`

Firewalls or access-control rules can restrict which subnets communicate. For example, guest devices can be allowed Internet access while being blocked from employee and Finance networks.

**Important security lesson:** Subnetting by itself does not guarantee security or stop every cyberattack. Security depends on correctly configured firewall/access-control rules, monitoring, and other protective measures.

## Class Exercise — Medical Clinic
A clinic has staff computers, billing computers containing patient payment information, medical devices, and Guest Wi-Fi.

A sensible design separates these groups into different subnets. The billing network needs strong protection because it handles sensitive payment information. Guest Wi-Fi should normally be prevented from accessing internal clinic networks. Any permitted access to the billing subnet should pass through approved security controls, such as firewall rules.

## Key Takeaways
- Copper uses electrical signals, fibre uses light, and wireless uses radio waves.
- The OSI model has seven layers; the TCP/IP model has four.
- Encapsulation adds protocol information before transmission; de-encapsulation processes it at the destination.
- Unicast is one-to-one, multicast is one-to-selected-group, and broadcast is one-to-all on the relevant broadcast network.
- Subnetting divides a larger network into smaller logical networks.
- Network separation improves organisation, but firewall and access-control policies are needed to control communication.

## Reflection
The recap connected network media, network models, and data transmission to the new topic of subnetting. Subnetting was challenging at first, so I need more practice identifying network and host portions, understanding CIDR notation, and explaining how firewall rules protect separated network sections.

*These notes summarise class material and guided learning. The clinic and company examples are learning scenarios, not live network configurations.*
