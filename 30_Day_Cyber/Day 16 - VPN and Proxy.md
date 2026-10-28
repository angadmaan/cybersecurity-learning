# Day 16 - VPN and Proxy (Oct 28)

Today I compared VPNs and proxies, since both sit between a client and the destination, yet solve pretty different problems.

A proxy usually operates at the application layer (HTTP/HTTPS or SOCKS) and forwards requests on behalf of a client. A forward proxy sits in front of clients, hiding client IPs or filtering outbound web traffic in an office network. A reverse proxy (like Nginx or Cloudflare) sits in front of servers, handling TLS termination, load balancing, and hiding backend server IPs.

A VPN creates an encrypted tunnel at the network or transport layer, routing all (or split-tunneled) device traffic through a VPN server. That protects traffic on untrusted networks like public Wi-Fi and lets remote employees reach internal company resources safely.

Looked into the main VPN protocols:
- IPsec: often used for site-to-site corporate VPNs, supports AH and ESP (ESP provides encryption + integrity).
- OpenVPN: runs over TLS, flexible on TCP or UDP.
- WireGuard: much smaller codebase, faster, uses modern cryptography, and is built into the Linux kernel.

One thing I noted is how much marketing around consumer VPNs exaggerates privacy. A VPN hides your traffic from your local Wi-Fi and ISP, which is useful, but it doesn't make you anonymous if you're logged into Google or accepting tracking cookies, and it just shifts trust from your ISP to the VPN provider.
