# Day 06 - IP Addressing (Oct 18)

Today I practiced IPv4 addressing and subnetting, which has always been the topic I slow down on the most.

Started by reviewing private IPv4 ranges defined in RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. Also noted loopback (`127.0.0.0/8`) and APIPA (`169.254.0.0/16`), which shows up when a machine fails to get an address from DHCP.

Then I worked through a handful of CIDR subnetting problems by hand without using an online calculator. For example, taking `192.168.10.0/26`:
- `/26` leaves 6 host bits (`32 - 26 = 6`), so `2^6 = 64` total addresses per subnet, and `62` usable host IPs after subtracting the network and broadcast addresses.
- Subnet mask is `255.255.255.192`.
- First subnet runs from `192.168.10.0` (network) to `192.168.10.63` (broadcast), with usable hosts `.1` through `.62`.

I messed up the second subnet range on my first try because I forgot the block size is 64, not 62, so the next network starts at `.64`. Doing five or six of these in a row fixed that mistake.

Briefly read through IPv6 basics at the end, mainly how 128-bit hex addresses work and why NAT isn't needed the same way it is in IPv4. Still way more comfortable with IPv4 for now, but at least I can recognize link-local `fe80::` addresses in logs when they show up.
