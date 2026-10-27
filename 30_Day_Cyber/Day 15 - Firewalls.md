# Day 15 - Firewalls (Oct 27)

Covered firewalls today, mostly how different types filter traffic and how rules get evaluated.

The main distinction I focused on was stateless vs stateful firewalls. A stateless packet filter checks each packet on its own against rules (source IP, destination IP, port, protocol) without remembering anything about earlier packets. A stateful firewall tracks active connections in a state table, so if an internal host sends an outbound request, the return traffic is automatically allowed back in without needing a wide-open inbound rule.

Then there are Next-Generation Firewalls (NGFWs) and Web Application Firewalls (WAFs), which inspect traffic up at Layer 7 instead of stopping at IPs and ports. A WAF, for instance, looks inside HTTP requests for things like SQL injection patterns or weird headers.

I practiced reading basic `ufw` and `iptables` rule syntax in my notes:
- Default deny incoming, allow outgoing
- Explicitly allow only required ports (like `22/tcp` for SSH or `443/tcp` for HTTPS)
- Rule order matters in `iptables` because packets match top-to-bottom on the first matching rule. Putting a broad `DROP` rule above an `ALLOW` rule will silently block the traffic you meant to permit.

Also reviewed network segmentation and DMZs. Putting public-facing web servers in a DMZ so they can't talk directly to the internal database network limits how far an attacker can move if the web server gets popped.
