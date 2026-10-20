# Day 08 - Linux Fundamentals (Oct 20)

Switched gears from networking to Linux today. Even though I already use the terminal for basic things, I wanted to review how the filesystem is laid out so I know where logs, configs, and binaries actually live when I'm investigating a system.

Walked through the standard directory tree:
- `/bin` and `/usr/bin`: user binaries and standard commands
- `/sbin`: system administration binaries
- `/etc`: configuration files (like `/etc/passwd`, `/etc/hosts`, `/etc/ssh/sshd_config`)
- `/var/log`: system and application logs, which is the main place to look during an investigation
- `/tmp`: temporary files, world-writable by default, often where scripts or payloads get dropped
- `/home` and `/root`: user home directories and the root user's home

I spent some time reading `/etc/passwd` and checking what each colon-separated field means: username, `x` placeholder for the password (which actually lives hashed in `/etc/shadow`), UID, GID, comment/GECOS field, home directory, and login shell. Noticing which accounts have `/usr/sbin/nologin` or `/bin/false` vs `/bin/bash` is a quick way to tell service accounts apart from real users.

Also checked `uname -a`, `whoami`, `id`, and `ps aux` to see running processes and user context. Getting comfortable reading the Linux filesystem without hunting around feels like it'll save a lot of time in later labs.
