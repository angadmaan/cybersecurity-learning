# Day 14 - Authentication (Oct 26)

Today I studied authentication, authorization, and accounting (AAA), along with how modern login flows actually work.

Authentication answers "who are you?", authorization answers "what are you allowed to do?", and accounting logs what you did. Mixing up authentication (`401 Unauthorized` in HTTP, which ironically means unauthenticated) and authorization (`403 Forbidden`) is something I still catch myself doing when reading web responses.

Reviewed the three main authentication factors:
- Something you know (passwords, PINs)
- Something you have (hardware security keys, authenticator apps, smart cards)
- Something you are (fingerprints, face recognition)

Looking at MFA methods, SMS-based OTPs are better than nothing, yet still weak against SIM swapping and phishing. Authenticator apps (TOTP) and FIDO2/WebAuthn hardware keys are much stronger, especially FIDO2 since it binds to the domain and blocks credential-harvesting phishing sites.

Spent the second half of the session reading about session management, OAuth 2.0, and JWTs (JSON Web Tokens). Decoded a sample JWT in my notes to see the three Base64URL-encoded parts: header, payload, and signature. One mistake developers apparently make is trusting the payload without verifying the signature, or leaving sensitive secrets inside the payload thinking Base64 hides them. Also noted common auth attacks: brute force, credential stuffing (reusing leaked passwords from other breaches), and password spraying (trying one common password across many accounts to avoid lockouts).
