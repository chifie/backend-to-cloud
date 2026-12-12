# Day 10 — Server Maintenance + Hardening Lab
**Date:** Friday, 11 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab done (Killercoda)

## The 3 questions when a server is sick
1. Is the service running? -> systemctl status <service>
2. What do the logs say? -> journalctl / /var/log
3. Is the disk full? -> df -h, du -sh

## journalctl
| Command | Shows |
|---|---|
| journalctl -u nginx | Logs for one service |
| journalctl -u nginx -f | Live logs |
| journalctl -u nginx --since "1 hour ago" | Recent logs |
| journalctl -p err -b | Errors since boot |
| journalctl --disk-usage | Journal size |
| journalctl --vacuum-size=200M | Shrink the journal |

## /var/log
| File | Content |
|---|---|
| /var/log/syslog | General system messages |
| /var/log/auth.log | Logins, sudo, SSH attempts |
| /var/log/nginx/access.log | Every HTTP request |
| /var/log/nginx/error.log | Nginx errors (502 reasons) |

Read with: tail -n 50, tail -f, less, grep "error".

## logrotate
- Rotates (access.log.1), compresses (.gz), deletes old logs.
- Config: /etc/logrotate.conf and /etc/logrotate.d/<app>.
- Nginx rule: daily, rotate 14, compress.
- Test: logrotate -d /etc/logrotate.d/nginx

## Disk space
- df -h -> how full each disk is (Use%). 100% = services crash.
- du -sh /var/log/* | sort -h -> which folder is big.
- Culprits: logs, old Docker images (docker system df / prune), DB dumps.
- Lab: created a 1 GB fake log with fallocate, found it with du, removed it.

## certbot
- Let's Encrypt certs expire every 90 days; certbot renews automatically.
- certbot renew --dry-run tests renewal safely (practise later on a VPS with a domain).

## Hardening lab (carried over from Day 3)
- adduser levina + usermod -aG sudo levina
- ufw allow 22/tcp FIRST, then 80, 443, then ufw enable
- /etc/ssh/sshd_config.d/99-hardening.conf: PermitRootLogin no, PasswordAuthentication no
- sshd -t (test config), sshd -T | grep (confirm)
- fail2ban: systemctl enable --now fail2ban; fail2ban-client status sshd

## Connection to work
UAT server /Data hit 100%: df -h -> du to find the folder -> clean logs/Docker images -> add logrotate so it doesn't happen again.
