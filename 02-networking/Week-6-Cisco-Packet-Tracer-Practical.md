# Cisco Packet Tracer Networking Practical

**Date:** 14 December 2026  
**Tool:** Cisco Packet Tracer

## Objective

Practise connecting two LANs and checking communication between devices on the network.

## Topology

The Packet Tracer workspace shows:

- **LAN 1:** a 2960 switch connected to two PCs and a printer.
- **LAN 2:** a second 2960 switch connected to two laptops, one PC and a server.
- **Router:** a Cisco 1941 router connecting the two LANs.

The topology provides a visual example of how switches connect devices within a LAN and how a router connects separate networks.

## Connectivity test

From PC0, I ran:

```text
ping 192.168.2.4
```

### Result

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

The four replies show that PC0 successfully reached the destination address during this test.

## What I practised

- Reading a two-LAN network topology in Packet Tracer.
- Identifying switches, end devices and a router.
- Using the `ping` command to test IP connectivity.
- Reading ping statistics to confirm whether packets were received.

## Evidence

### Packet Tracer topology

![Two-LAN Packet Tracer topology](<evidence/WhatsApp Image 2026-12-14 at 14.11.29.jpeg>)

### Successful ping test

![PC0 ping test showing four replies and 0% packet loss](<evidence/WhatsApp Image 2026-12-14 at 14.13.26.jpeg>)

## Reflection

This practical helped me connect the network diagram to a real connectivity test. The successful ping confirmed communication with the destination IP address in this Packet Tracer scenario.
