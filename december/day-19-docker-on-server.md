# Day 19 — Docker on a Server + Week 3 Review
**Date:** Sunday, 20 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Practical pending

## Idea
Everything from this week (Compose, volumes, Nginx) moves to a real server (physical or VPS). Docker itself must be set up properly as a server service.

## Key points
1. **Install from Docker's official repo** (`download.docker.com`: `docker-ce`, `docker-compose-plugin`), not Ubuntu's older package.
2. **Docker is a systemd service**
   ```bash
   sudo systemctl enable --now docker   # start now + on every boot
   systemctl status docker
   journalctl -u docker                 # Docker's own logs
   ```
3. **docker group** → `sudo usermod -aG docker $USER`, then log out/in.
   Being in the docker group = root-level power → give it only to admins.
4. **Apps come back after reboot** → Docker `enable`d + `restart: unless-stopped` in compose.
5. **Docker bypasses ufw** → a published port (`-p 5432:5432`) is open to the world even if ufw blocks it.
   - Don't publish internal ports (db, app); publish only Nginx.
   - Or bind to localhost only: `"127.0.0.1:5432:5432"`.
6. **Docker fills the disk** (old images, container logs, unused volumes)
   ```bash
   docker system df
   docker system prune
   ```
   Limit container logs in `/etc/docker/daemon.json`:
   ```json
   { "log-driver": "json-file", "log-opts": { "max-size": "10m", "max-file": "3" } }
   ```

## Practical (Killercoda)
- `docker run -d -p 5432:5432 ...` → `ss -tulpn | grep 5432` shows `0.0.0.0:5432` (open to all)
- `-p 127.0.0.1:5432:5432` → shows `127.0.0.1:5432` (local only)

## Week 3 review
Compose → volumes / networks / GHCR → Spring Data JPA → Flyway + validation → troubleshooting (502/504, port in use, disk full, service won't start) → full stack (db + app + Nginx) with one command → Docker on a server.

## Connection to work
UAT `/Data` at 100% → check `docker system df`, prune old images, set container log limits.
