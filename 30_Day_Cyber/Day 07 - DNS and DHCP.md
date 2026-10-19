# Day 07 - DNS and DHCP (Oct 19)

Looked into DNS and DHCP today since both run quietly in the background on almost every network until something breaks or gets spoofed.

For DHCP, I traced the DORA sequence: Discover, Offer, Request, Acknowledge. A new client broadcasts a Discover packet looking for a DHCP server, gets an Offer with an available IP, sends a Request to accept it, and gets an Ack along with the subnet mask, default gateway, and DNS server. The security angle here is rogue DHCP servers and DHCP starvation, where an attacker exhausts the IP pool or hands out their own machine as the gateway.

For DNS, I practiced querying records using `dig` and `nslookup`:
- `A` records for IPv4 addresses and `AAAA` for IPv6
- `MX` for mail servers
- `NS` for authoritative nameservers
- `TXT` for things like SPF and domain verification

Running `dig +trace example.com` showed the whole resolution path from the root servers down to the TLD server and then the authoritative nameserver. That made recursive vs iterative queries much clearer.

From a security standpoint, DNS shows up everywhere: DNS tunneling to sneak data out of a restricted network, DNS cache poisoning to redirect users, and plain unencrypted UDP port 53 queries leaking what sites a host is visiting. Checked my local resolver settings to see what DNS server my machine was actually pointing to.
