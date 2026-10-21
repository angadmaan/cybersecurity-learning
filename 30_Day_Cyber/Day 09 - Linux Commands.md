# Day 09 - Linux Commands (Oct 21)

Spent today practicing day-to-day Linux commands, especially text processing and piping, since log analysis in a terminal basically comes down to filtering text quickly.

I created a small dummy log file and practiced chaining `cat`, `grep`, `sort`, `uniq`, `awk`, and `wc` together:

```bash
grep "Failed password" sample.log | awk '{print $11}' | sort | uniq -c | sort -nr
```

I kept forgetting `sort` before `uniq -c` at first, which leaves duplicate lines uncounted if they aren't adjacent. Once I remembered `uniq` only collapses neighboring lines, the pipeline made sense.

Also practiced `find` for locating files by name, size, or modification time:
- `find /var/log -name "*.log" 2>/dev/null`
- `find . -type f -mtime -1`

Redirecting `2>/dev/null` to hide "Permission denied" noise when searching system directories as a non-root user is something I definitely need to keep in muscle memory.

Reviewed `head`, `tail -f` for watching live log updates, `less` for paging through larger files, and `cut` as a simpler alternative to `awk` when splitting on a fixed delimiter like `:` in `/etc/passwd`. Nothing too advanced today, just getting faster on the command line without looking up flags every two minutes.
