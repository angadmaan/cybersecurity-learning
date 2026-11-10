# Day 29 - Security Best Practices (Nov 10)

Used today to pull together practical security best practices across hosts, networks, and accounts, instead of looking at individual attacks in isolation.

Most breaches don't happen because of some exotic zero-day; they happen because basic hygiene was skipped. A few core principles I wrote down and want to keep front of mind:
- **Least Privilege**: Users, services, and scripts should only have the permissions they actually need. Don't run web apps as `root` or give everyone domain admin.
- **Defense in Depth**: Never rely on a single control. If the perimeter firewall fails, network segmentation, host firewalls, MFA, and endpoint logging should still catch or slow down the attacker.
- **Patch Management**: Keep OSes, browsers, and third-party dependencies updated, prioritizing internet-facing systems and known exploited CVEs.
- **Secure Configurations / Hardening**: Disable unused services and ports, remove default credentials, enforce SSH key auth instead of password logins where possible.
- **3-2-1 Backup Rule**: Keep 3 copies of data, on 2 different media types, with 1 copy offsite (and ideally immutable/offline so ransomware can't encrypt your backups too).
- **Logging and Monitoring**: If you aren't collecting logs centrally and alerting on anomalies, you won't even know you were breached until months later.

Nothing flashy here, just the baseline habits that make an environment much harder to break into.
