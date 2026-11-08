# Day 27 - Social Engineering Awareness (Nov 08)

Spent today on social engineering, which is weird to study compared to technical topics because it targets human psychology rather than software bugs.

Reviewed the main techniques attackers rely on:
- **Phishing**: Mass emails pretending to be a bank, IT support, or delivery service.
- **Spear phishing**: Targeted emails tailored to a specific person or company using details pulled from LinkedIn or company websites.
- **Whaling**: Going after executives or finance teams (like fake CEO urgent wire transfer requests).
- **Vishing and Smishing**: Voice calls and SMS texts.
- **Pretexting and Baiting**: Inventing a believable story (pretending to be a vendor or new intern) or leaving infected USB drives in a parking lot.

Looked at a few sample phishing emails to practice spotting red flags: mismatched display names vs actual sender domains, lookalike domains (`paypa1.com` or subtle typos), artificial urgency ("account suspended in 2 hours"), generic greetings, and unexpected attachments like `.html`, `.iso`, or macro-enabled `.docm` files.

On the defense side, awareness training helps, yet people will still click things when they're tired or rushed. Technical controls have to back up training: SPF, DKIM, and DMARC to block spoofed domains, email attachment sandboxing, and phishing-resistant MFA (FIDO2) so even if someone enters their password on a fake login page, the attacker still can't get in.
