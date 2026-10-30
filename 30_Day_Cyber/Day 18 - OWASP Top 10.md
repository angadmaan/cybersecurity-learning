# Day 18 - OWASP Top 10 (Oct 30)

Went through the OWASP Top 10 (2021 list) today to get a high-level map of the most common web application risks. Instead of trying to memorize every sub-detail, I wrote a short note on what each category actually looks like in plain terms.

The ones that stood out most to me:
- **A01 Broken Access Control**: moved up to #1. Things like changing `?user_id=102` to `?user_id=101` (IDOR) and viewing someone else's account because the server only checked if you were logged in, not if you owned the record.
- **A02 Cryptographic Failures**: sending data over HTTP, using weak hashes, or hardcoding keys in source code.
- **A03 Injection**: SQL injection, command injection, anything where untrusted user input gets interpreted as code.
- **A04 Insecure Design**: missing security controls at the architecture level before code is even written.
- **A05 Security Misconfiguration**: default admin passwords, verbose stack traces in production, open cloud buckets.
- **A06 Vulnerable and Outdated Components**: running old libraries with known CVEs (like the Log4j mess).
- **A07 Identification and Authentication Failures**: weak password rules, missing rate limiting, bad session handling.
- **A08–A10**: software/data integrity failures, insufficient logging and monitoring, and SSRF (Server-Side Request Forgery, where an app fetches internal URLs on an attacker's behalf).

Having this list organized in my own words makes it easier to connect individual bugs I read about later back to a broader category.
