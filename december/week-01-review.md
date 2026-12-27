# Week 1 Review — 2 to 6 Dec 2026
**Date:** Sunday, 6 Dec 2026

## Topics completed
- Day 1: server types, sudo user, SSH keys ✅ (lab done)
- Day 2: Nginx reverse proxy + systemd ✅ (lab done)
- Day 3: server hardening — theory ✅, lab done ✅ (23 Dec revision: SSH keys, ufw, fail2ban)
- Day 4: Java refresh, PostgreSQL server, HTTPS theory ✅

## What I built
- A FastAPI app running as a systemd service behind Nginx on Killercoda
- SSH key login without a password
- My learning repo `backend-to-cloud` with daily notes, pushed with Git from Fedora

## What I can now explain without notes
- The difference between physical, dedicated, VPS and cloud servers
- The request path: client → Nginx (80) → app (127.0.0.1:8000)
- Why 502 Bad Gateway means the app (upstream) is down
- Why my team's deploy failed with `connection refused 127.0.0.1:5433`

## What was hard
- Long pastes breaking in the browser terminal
- Keeping up every day while working full time

## Errors I hit and how I fixed them
- `apt` cut off when pasting many commands → run one command at a time
- nano "Write to File" empty / extra `X` in filename → type the name, save before exit
- `git push orgin` → typo, it's `origin`

## Am I on schedule?
- Notes up to date. All Week 1 labs done ✅ (Day 3 lab completed 23 Dec; Nginx + systemd + PostgreSQL redone for hotspot 27 Dec). Only HTTPS waits for a VPS.

## Focus for Week 2
- Docker, Docker Compose, Spring Boot basics
- Do the labs, not only the reading

## Revision practicals (23 & 27 Dec 2026) ✅
Rebuilt a full hotspot server on Killercoda:
`client → :80 Nginx → :8080 app (systemd, Restart=always) → :5432 PostgreSQL (127.0.0.1 only)`
plus SSH key login with root/password login disabled, ufw (22/80/443) and fail2ban.
