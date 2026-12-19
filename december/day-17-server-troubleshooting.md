# Day 17 — Server Troubleshooting
**Date:** Friday, 18 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Practical pending

## The method (always the same 4 steps)
1. What exactly is broken? → `curl -i` (status code + error text). Don't guess.
2. Is the service running? → `systemctl status <service>` / `docker ps -a`
3. What do the logs say? → `journalctl -u <service> -n 50` / `docker logs`
4. Is a resource the problem? → port (`ss -tulpn`), disk (`df -h`), memory (`free -h`)

Change ONE thing at a time, then test again.

## 502 vs 504
| Error | Meaning | Usual cause |
|---|---|---|
| 502 Bad Gateway | Nginx got nothing / connection refused from the app | App stopped, crashed, or on a different port than `proxy_pass` |
| 504 Gateway Timeout | The app was too slow to answer | Stuck app, slow DB query, timeout too short |

Check: `tail -n 20 /var/log/nginx/error.log`
- `connect() failed (111: Connection refused)` → 502
- `upstream timed out` → 504

## Port already in use
- Log says: `Address already in use` / `bind() failed`
- `ss -tulpn | grep :8000` → shows which process holds the port (+ PID)
  - `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numbers
- Fix: stop that process (`systemctl stop ...`, `kill <PID>`) or move one app to another port

## Disk full
- Symptoms: `No space left on device`, services crash, DB refuses writes
- `df -h` → which disk is at 100%
- `du -xh / --max-depth=1 | sort -h | tail` → biggest folders; go deeper into the big one
- Common culprits: `/var/log`, systemd journal (`journalctl --vacuum-size=200M`), Docker (`docker system df`, `docker system prune`), old backups
- Gotcha: deleting a log that a running process still has open does NOT free space until that process restarts
  - `lsof +L1` → shows deleted-but-open files
  - Empty a live log safely with `truncate -s 0 file` instead of `rm`

## Service won't start
- `systemctl status myapp` → state (`failed`) + last log lines
- `journalctl -u myapp -n 50 --no-pager` → full reason
- Common causes: typo / wrong path in `ExecStart` (`status=203/EXEC`), missing file or permission, bad config, port in use, crash loop with `Restart=always`
- After editing a unit file: `systemctl daemon-reload`, then `systemctl restart myapp`
- Nginx: always `nginx -t` before `systemctl reload nginx`

## Connection to work
- UAT `/Data` at 100% → `df -h`, `du` to find the folder, clean logs / Docker images, add logrotate
- "Connection refused" → service down, or wrong host/port
