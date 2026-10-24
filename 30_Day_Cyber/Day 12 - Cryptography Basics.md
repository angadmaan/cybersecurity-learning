# Day 12 - Cryptography Basics (Oct 24)

Started cryptography today by focusing on the core concepts before getting into specific algorithms tomorrow.

Main thing I wanted to clear up for myself was the difference between encoding, encryption, and hashing, because people toss those words around like they mean the same thing. Encoding (like Base64 or URL encoding) is just changing data into another format so systems can transport or read it. There's no secret key, and anyone can reverse it in two seconds. Encryption scrambles data using a key so only someone with the right key can read it. Hashing is one-way; you can't reverse a hash back into the original input.

I played around with `base64` in the terminal just to remind myself why it's not security:
```bash
echo "hello world" | base64
echo "aGVsbG8gd29ybGQK" | base64 -d
```

Then I read up on symmetric vs asymmetric encryption. Symmetric uses the same shared key to encrypt and decrypt (fast, good for bulk data, but hard to share the key safely). Asymmetric uses a public/private key pair (slower, solves the key distribution problem, and also enables digital signatures).

That's why TLS uses both: asymmetric cryptography to safely exchange a session key during the handshake, then symmetric encryption for the actual traffic. Also briefly looked at Kerckhoffs's principle, which says a cryptosystem should stay secure even if everyone knows how the algorithm works, as long as the key stays secret.
