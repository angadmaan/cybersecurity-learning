# Day 13 - Encryption and Hashing (Oct 25)

Followed up yesterday's intro with actual algorithms for encryption and hashing, plus how passwords should be stored.

On the symmetric side, AES (128, 192, or 256-bit) is the standard, while older ciphers like DES and RC4 are broken and shouldn't be used. On the asymmetric side, RSA and ECC (Elliptic Curve Cryptography) are the main ones, with ECC giving similar security to RSA using much smaller keys.

For hashing, I tested `md5sum`, `sha1sum`, and `sha256sum` (using `shasum` on macOS) on a test string. MD5 and SHA-1 are both considered broken for security because collision attacks exist, even though you still see MD5 checksums on old download pages. SHA-256 is fine for file integrity checks, but it's actually bad for password storage on its own because it's too fast. An attacker with a GPU can brute-force billions of SHA-256 hashes per second.

That's where salting and slow key derivation functions come in. Adding a unique random salt per user stops precomputed rainbow tables from working, and algorithms like `bcrypt`, `scrypt`, or `Argon2` intentionally add computational cost so brute-forcing is painfully slow.

Also read about digital signatures: hash the message, encrypt the hash with your private key, and anyone with your public key can verify both who sent it and that it wasn't tampered with.
