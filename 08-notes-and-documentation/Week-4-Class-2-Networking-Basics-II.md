# Week 4 — Class 2: Networking Basics II

## 1. Network Transmission Classification

- **Unicast:** Sends data from one source to one destination.
- **Multicast:** Sends data from one source to a selected group of destinations.
- **Broadcast:** Sends data from one source to all devices on the local network.

## 2. Ports and Port Numbers

- **Ports** are logical communication endpoints that allow different applications and network services to communicate on a device.
- Port numbers help the operating system direct network traffic to the correct service or application.

## 3. Network Protocols

- **Network protocols** are agreed rules that determine how data is formatted, transmitted and received between devices.
- They allow different devices and systems to communicate.

## 4. DNS, TCP and UDP

- **DNS:** Translates domain names (such as google.com) into IP addresses.
- **TCP:** Connection-oriented and provides reliable, ordered delivery of data.
- **UDP:** Connectionless and has lower overhead, but does not guarantee delivery or order.

## 5. DHCP and DORA

**DHCP** automatically assigns IP configuration, including IP addresses, to devices on a network.

DORA is the four-step DHCP process:

1. **Discover:** The device searches for a DHCP server.
2. **Offer:** The DHCP server offers an available IP address.
3. **Request:** The device requests the offered address.
4. **Acknowledge:** The DHCP server confirms the assignment.

## 6. Common Network Threats

- **Denial of Service (DoS):** Overwhelms a system or service so legitimate users cannot access it.
- **Spoofing:** Fakes an identity or identifier to appear trusted, such as an IP address or email sender.
- **Sniffing:** Captures and observes network packets travelling across a network.
- **Man-in-the-Middle (MITM):** An attacker intercepts communication between two parties and may relay or alter messages.

## 7. Network Defence Mechanisms

### Firewall
- Filters incoming and outgoing network traffic using predefined security rules.
- Blocks traffic that is not authorised by those rules.

### IDS and IPS
- **IDS (Intrusion Detection System):** Monitors activity and alerts when suspicious behaviour is detected.
- **IPS (Intrusion Prevention System):** Detects threats and can take automatic action, such as blocking malicious traffic.

### VPN (Virtual Private Network)
- Creates an encrypted tunnel over a network, such as the public internet.
- Helps protect data when using untrusted networks, including public Wi-Fi.
- A VPN client connects to a VPN server, where the user is authenticated before access is established.
- Websites generally see the VPN server's IP address rather than the user's public IP address. A VPN does not guarantee complete anonymity.

## 8. Defence-in-Depth

- **Defence-in-Depth** uses multiple layers of security to protect systems and data.
- No single security measure is sufficient on its own.
- If one layer fails, other layers may still provide protection.

Common layers:
1. Policies and people
2. Physical security
3. Perimeter security
4. Network security
5. Endpoint security
6. Application security
7. Data security

## Quick Revision

| Term | Main idea |
|---|---|
| Unicast | One sender to one receiver |
| Multicast | One sender to a selected group |
| Broadcast | One sender to all devices on the network |
| Ports | Logical endpoints for network services |
| Protocols | Rules for network communication |
| DNS | Domain names to IP addresses |
| DHCP | Automatically assigns IP configuration |
| DORA | Discover, Offer, Request, Acknowledge |
| DoS | Overloads a service |
| Spoofing | Fakes an identity or identifier |
| Sniffing | Captures network traffic |
| MITM | Intercepts communication |
| Firewall | Filters network traffic |
| IDS | Detects and alerts |
| IPS | Detects and can block |
| VPN | Encrypted network tunnel |
| Defence-in-Depth | Multiple security layers |
