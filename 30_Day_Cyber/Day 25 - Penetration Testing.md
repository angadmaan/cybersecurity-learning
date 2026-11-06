# Day 25 - Penetration Testing (Nov 06)

Followed up yesterday's notes with penetration testing methodology. Where vulnerability scanning stops at "this looks vulnerable," a pentest goes further to chain findings together and prove what an attacker can actually reach or exfiltrate, within agreed rules of engagement.

Walked through the standard phases of a pentest:
1. **Pre-engagement**: Scope, rules of engagement, written authorization, emergency contacts. Doing anything before this is signed is just unauthorized access.
2. **Reconnaissance / Information Gathering**: Passive (OSINT, DNS records, job postings, Shodan) and active (port scanning, directory busting).
3. **Vulnerability Analysis / Enumeration**: Digging into specific services found during recon (SMB shares, web endpoints, SSH versions).
4. **Exploitation**: Gaining initial access or proving a flaw can be abused.
5. **Post-exploitation & Lateral Movement**: Privilege escalation, checking what data or other hosts can be reached from that foothold.
6. **Reporting**: Honestly the part clients actually pay for: clear findings, reproduction steps, risk ratings, and practical fixes.

Also noted the difference between black-box (no prior info), gray-box (partial info, like a standard user account or architecture diagram), and white-box (full source code and network docs). Most real-world engagements lean gray-box because time is limited and clients want thorough coverage rather than watching testers spend three days guessing URLs.
