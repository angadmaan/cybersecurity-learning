# Day 03 - Networking Fundamentals (Oct 15)

Spent today reviewing basic networking concepts, mostly how devices actually find each other on a local network versus across the internet.

I traced a simple request from my laptop to a website in my notes. On a local LAN, devices talk using MAC addresses at the link layer, and switches keep a table mapping MAC addresses to physical ports. Once traffic needs to leave the local network, it goes to the default gateway (the router), which uses IP addresses to forward packets toward the destination.

I ran `ip a`, `ip route`, and `arp -a` on my machine to see what my own setup looks like right now. Seeing the gateway IP and the cached MAC addresses in the ARP table helped connect the theory to something real. I also tested `ping` and `traceroute` to a couple of public domains to watch the hop count and latency change along the path. One thing that caught me off guard was how many intermediate routers drop ICMP packets, so `traceroute` just prints `* * *` for those hops even though the connection works fine.

Reviewed common topologies (star, mesh, bus) and the difference between a hub, a switch, and a router. Hubs just broadcast everything out of every port, which is why nobody really uses them anymore and why packet sniffing used to be trivial on old networks. Tomorrow I'll map these layers onto the OSI model.
