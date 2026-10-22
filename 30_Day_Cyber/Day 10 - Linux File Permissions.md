# Day 10 - Linux File Permissions (Oct 22)

Today I worked through Linux file permissions, ownership, and special permission bits.

Every file and directory has three permission groups: owner (`u`), group (`g`), and others (`o`), with read (`r = 4`), write (`w = 2`), and execute (`x = 1`). Looking at `ls -la` output like `-rwxr-xr--`, I practiced reading it both symbolically and in octal (`754`). One detail that used to trip me up is what `x` means on a directory: without execute permission on a directory, you can't `cd` into it or access files inside it, even if you have read permission.

I tested `chmod` and `chown` on a scratch directory:
- `chmod 600 secret.txt` so only the owner can read and write
- `chmod +x script.sh` to make a script executable
- `chown user:group file` for changing ownership

Then I read up on special permissions: SUID, SGID, and the sticky bit.
- SUID (`4xxx`, shows as `s` in the owner execute slot): runs the binary with the file owner's privileges, like `/usr/bin/passwd` running as root so normal users can update their own password.
- Sticky bit (`1xxx`, shows as `t` at the end, like on `/tmp`): lets users create files in a shared folder, but stops them from deleting someone else's files.

Tried running `find / -perm -4000 2>/dev/null` just to see what SUID binaries exist by default. Knowing how to spot unusual SUID files is a classic privilege escalation check.
