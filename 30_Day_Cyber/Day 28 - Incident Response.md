# Day 28 - Incident Response (Nov 09)

Today I reviewed the NIST Incident Response lifecycle (SP 800-61), since knowing how teams actually handle a breach ties together all the log, network, and endpoint topics from earlier weeks.

Walked through the four main phases:
1. **Preparation**: Having playbooks, central logging (SIEM), backups, contact lists, and response tools ready before anything happens. Trying to figure out who has admin access to the firewall during an active incident is too late.
2. **Detection and Analysis**: Triaging alerts, checking logs, confirming whether something is a true positive or a false alarm, and figuring out the scope (which hosts, which accounts, how they got in).
3. **Containment, Eradication, and Recovery**:
   - Containment: Stop the bleeding first: isolate the infected host from the network, disable compromised accounts, and block C2 IPs. Also note short-term vs long-term containment, and preserving volatile memory/logs before wiping anything.
   - Eradication: Remove the malware, delete persistence mechanisms, patch the entry point.
   - Recovery: Restore from clean backups, reset credentials, monitor closely for re-infection.
4. **Post-Incident Activity (Lessons Learned)**: Write up what happened, what worked, what slowed the team down, and update detections or controls so the same thing doesn't happen twice.

Reminded myself of the Deloitte and AIG Forage simulations I did earlier, since this framework maps pretty cleanly onto how those exercises were structured.
