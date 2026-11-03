# Day 22 - Nmap Fundamentals (Nov 03)

Today I practiced Nmap for network discovery and port scanning, sticking to my own local network and `scanme.nmap.org` so everything stays strictly authorized.

Reviewed the core scan flags and what each one actually sends on the wire:
- `nmap -sS <target>`: TCP SYN (stealth/half-open) scan. Sends a `SYN`, waits for `SYN-ACK`, and sends `RST` instead of completing the handshake. Needs root/sudo privileges.
- `nmap -sT <target>`: Full TCP connect scan, used when running without root.
- `nmap -sU <target>`: UDP scan. Super slow because open UDP ports often don't reply at all, so `open|filtered` shows up a lot.
- `nmap -sV <target>`: Service/version detection.
- `nmap -O <target>`: OS fingerprinting.
- `nmap -sC <target>`: Runs default NSE (Nmap Scripting Engine) scripts.

Tested a quick scan on my local router IP and `scanme.nmap.org`:
```bash
nmap -sV -p 22,80,443 scanme.nmap.org
```

Also looked at host discovery (`-sn` for ping sweep without port scanning), `-Pn` to skip host discovery when targets block ICMP, and timing templates (`-T4` for faster scans on reliable networks). Saving output with `-oN` or `-oA` is another habit I want to build early so I don't have to re-run scans just because I closed a terminal window.
