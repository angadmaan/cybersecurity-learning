# Day 11 - Windows Security (Oct 23)

Shifted to Windows security today. Since I spend most of my study time in Linux or macOS, Windows internals always feel a bit less familiar, so I focused on the parts that come up most in SOC and sysadmin work.

Started with how Windows handles users, groups, and privilege separation. Even an administrator account doesn't run everything with full admin rights by default because of User Account Control (UAC), which prompts before elevating a process. I also reviewed built-in accounts like `SYSTEM` (higher privileges than a normal local admin) and `Administrator`.

Spent most of the session reading about Windows Event Logs and which Event IDs actually matter when checking for suspicious logins or persistence:
- `4624`: successful logon
- `4625`: failed logon
- `4672`: special privileges assigned to a new logon
- `4688`: a new process has been created
- `7045`: a new service was installed

Looked into the Windows Registry structure as well (`HKLM`, `HKCU`, and Run keys like `Software\Microsoft\Windows\CurrentVersion\Run`), because malware and persistence scripts love hiding startup entries there.

Finally, I briefly reviewed Active Directory basics: domains, domain controllers, Group Policy Objects (GPOs), and Kerberos authentication. I didn't set up a Windows lab VM today, so it was all reading and note-taking, which means I'll need to revisit PowerShell and Event Viewer hands-on later.
