# Day 02 - CIA Triad (Oct 14)

Today I focused on the CIA triad: confidentiality, integrity, and availability. On paper it looks like a simple three-word definition, so I tried walking through real scenarios to see how each part breaks in practice.

Confidentiality is about keeping data away from people who shouldn't see it. Examples I jotted down were encrypting a laptop disk, using HTTPS instead of plain HTTP, and setting proper file permissions so a normal user can't read `/etc/shadow`.

Integrity means making sure data hasn't been altered in transit or while sitting on a disk. I tested `sha256sum` on a small text file in my terminal, changed a single character inside it, and ran the hash again. Watching the entire output change from one tiny edit made the concept stick way better than just reading about checksums.

Availability is the one I used to overlook. A system can be locked down with strong encryption and strict permissions, yet still fail if nobody can reach it when they need it. DDoS attacks, hardware failures, or even a bad firewall rule that drops legitimate traffic all break availability.

I also read a bit about the Parkerian hexad, which adds possession, authenticity, and utility to the original three. Most courses still stick to CIA as the baseline, though, and honestly keeping those three straight when analyzing a breach already covers most of the picture.
