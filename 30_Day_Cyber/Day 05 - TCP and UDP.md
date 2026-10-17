# Day 05 - TCP and UDP (Oct 17)

Worked through TCP and UDP today, focusing on why both exist and how their behavior affects security scanning and traffic analysis.

TCP is connection-oriented. Before any actual data moves, both sides do the three-way handshake: client sends `SYN`, server replies with `SYN-ACK`, client sends `ACK`. If packets get lost or arrive out of order, TCP tracks sequence numbers and retransmits them. That reliability is why HTTP, SSH, and SMTP run over TCP. From a security angle, I read up on how SYN floods abuse this by sending tons of `SYN` packets with spoofed source IPs, leaving half-open connections sitting in the server's queue.

UDP skips the handshake and doesn't guarantee delivery or ordering. It just fires datagrams and moves on. That makes it fast and lightweight, which is why DNS lookups, DHCP, video calls, and online games rely on it.

I also reviewed common well-known ports so I stop having to look them up every time:
- `21` FTP, `22` SSH, `23` Telnet
- `25` SMTP, `53` DNS (UDP mostly, TCP for zone transfers)
- `80` HTTP, `443` HTTPS
- `3389` RDP

Checked my local listening sockets using `ss -tuln` (or `lsof -i` on macOS) to see which ports were open on my own machine and whether they were bound to `127.0.0.1` or `0.0.0.0`. Seeing `0.0.0.0` vs localhost makes a big difference when thinking about what's exposed to the network.
