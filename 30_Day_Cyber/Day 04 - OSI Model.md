# Day 04 - OSI Model (Oct 16)

Today was all about the 7-layer OSI model and how it compares to the 4-layer TCP/IP model people actually use in the real world.

I wrote out the seven layers from bottom to top (Physical, Data Link, Network, Transport, Session, Presentation, Application) and tried to pair each one with concrete protocols and security issues instead of just memorizing a mnemonic.

- Layer 1 (Physical): cables, Wi-Fi signals, bits on the wire.
- Layer 2 (Data Link): Ethernet frames, MAC addresses, switches, ARP spoofing.
- Layer 3 (Network): IP packets, routers, ICMP, IP spoofing.
- Layer 4 (Transport): TCP segments, UDP datagrams, ports, SYN floods.
- Layer 5-7 (Session, Presentation, Application): TLS encryption, DNS, HTTP, SSH, SQL injection.

In practice, layers 5, 6, and 7 blur together a lot. That's why the TCP/IP model groups them into a single Application layer. When someone says "Layer 7 firewall" or "Layer 4 load balancer," it's still OSI terminology they're referencing, so knowing the numbers matters when reading documentation.

I spent the last part of the session walking through encapsulation: data gets wrapped with a TCP header, then an IP header, then an Ethernet frame header and trailer before leaving the NIC. On the receiving side, each layer strips its own header off in reverse order. Nothing fancy today, just making sure I can place a protocol or attack at the right layer without guessing.
