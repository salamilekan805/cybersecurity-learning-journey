# Week 3, Class 2 — Networking Basics I

## Overview
A computer network is a group of connected devices that communicate and share data or resources. Networking knowledge helps cybersecurity professionals understand how devices communicate, where problems occur, and how to protect systems.

## Network Types
- **PAN (Personal Area Network):** Short-range connections around an individual, such as Bluetooth devices.
- **LAN (Local Area Network):** A network within a limited area, such as a home, office, or school.
- **MAN (Metropolitan Area Network):** A network spanning a city or metropolitan area.
- **WAN (Wide Area Network):** A network spanning large geographical areas. The Internet is a familiar example.

## Network Topologies
- **Bus:** Devices share a main backbone cable; problems with the backbone can affect the network.
- **Star:** Devices connect to a central device, commonly a switch. A single endpoint cable failure usually affects that endpoint, while a central-device failure may affect many.
- **Ring:** Devices form a loop; traffic follows the ring. The impact of failure depends on the implementation.

## Network Devices
- **Hub:** Repeats incoming traffic to all ports.
- **Switch:** Connects devices on a LAN and forwards Ethernet frames using MAC-address information.
- **Router:** Connects different networks and forwards packets using IP information.
- **Firewall:** Controls network traffic according to security rules.
- **Endpoint:** A device such as a laptop, phone, or printer.
- **Server:** Provides data, services, or resources to other devices.

## MAC and IP Addresses
- **MAC address:** A link-layer identifier associated with a network interface; commonly represented as six hexadecimal pairs (for example, `00:1A:2B:3C:4D:5E`). Switches use MAC-address information to forward frames on a LAN.
- **IP address:** A logical address used to identify an interface and support communication across networks.
- **IPv4:** 32 bits, represented as four decimal octets (for example, `192.168.1.100`).
- **IPv6:** 128 bits, represented in hexadecimal groups separated by colons (for example, `2001:db8::1`).

## Private and Public IPv4
Private IPv4 ranges:
- `10.0.0.0/8`
- `172.16.0.0/12` (172.16.0.0–172.31.255.255)
- `192.168.0.0/16`

Private addresses are used within local networks. Public addressing and routing allow communication across the Internet; routers commonly use NAT to allow multiple devices to share an external IPv4 address.

## Historical IPv4 Address Classes
- Class A: 1–126 in the first octet (historical classful range)
- Class B: 128–191
- Class C: 192–223
- Class D: 224–239 (multicast)
- Class E: 240–255 (reserved/experimental)

Classful addressing is historical; modern networks generally use CIDR and subnetting.

## Network Media
Networks may carry signals using copper cables (electrical signals), fiber-optic cables (light), or wireless radio waves.

## OSI Model
1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

MAC addresses and switching are commonly associated with Layer 2 (Data Link). IP addressing and routing are associated with Layer 3 (Network).

## TCP/IP Model
- **Application:** Examples include HTTP and DNS.
- **Transport:** TCP and UDP.
- **Internet:** IP.
- **Network Access:** Technologies such as Ethernet and Wi-Fi.

## Encapsulation
As data moves through the layers while being sent, protocol information is added (encapsulation). On receipt, the layers process and remove the corresponding information (de-encapsulation).

## Troubleshooting Practice — Key Takeaways
During scenario-based practice, I worked through:
- Checking physical cable connections when several devices cannot connect.
- Considering IP configuration, default gateway, and connectivity to the gateway when troubleshooting.
- Recognising that successful communication with a public IP address but failure to resolve domain names may indicate a DNS issue.
- Checking whether a shared printer is correctly added and whether a computer is connected to the appropriate network.
- Investigating shared infrastructure, ISP problems, or congestion when an entire office experiences slow connectivity.
- Recognising phishing emails and reporting them through an organisation's appropriate security channels.
- Investigating unknown Wi-Fi devices and using authorised network controls to restrict access and improve security.

## Reflection
This class strengthened my understanding of network types, topologies, devices, addressing, network models, and the importance of structured troubleshooting. Scenario practice helped me apply concepts instead of only memorising definitions.

*These troubleshooting scenarios were learning exercises, not live investigations of a real network.*
