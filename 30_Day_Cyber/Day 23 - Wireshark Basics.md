# Day 23 - Wireshark Basics (Nov 04)

Worked with Wireshark today to look at raw packets instead of just reading about them in notes.

Opened a capture on my active Wi-Fi interface while running a few `ping`, `dig`, and `curl` commands in another terminal, then stopped the capture so the packet list wouldn't keep scrolling. At first it's overwhelming how much background noise sits on a normal network (mDNS, ARP, TLS handshakes, SSDP), so display filters are the only way to stay sane.

Practiced common display filters (different syntax from capture filters, which use BPF):
- `ip.addr == 192.168.1.1`
- `dns` or `http` or `icmp`
- `tcp.port == 443`
- `tcp.flags.syn == 1 && tcp.flags.ack == 0` (useful for spotting SYN scans or new connections)

Right-clicking a packet and choosing **Follow -> TCP Stream** (or HTTP Stream) was the coolest part. It stitches all the fragments of a conversation into one readable window. For plain HTTP, you see the exact headers and HTML body; for HTTPS, you see the TLS handshake (Client Hello, Server Hello, certificate exchange) followed by encrypted application data.

Also saved a small `.pcapng` file and checked `Statistics -> Conversations` and `Protocol Hierarchy`, which gives a quick summary of who is talking to whom and what protocols are eating up traffic.
