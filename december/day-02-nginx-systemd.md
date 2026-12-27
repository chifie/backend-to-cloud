# Day 2 — Nginx Reverse Proxy + systemd
**Date:** Thursday, 3 Dec 2026 (Week 1 · Servers)
**Where:** Killercoda Ubuntu 24.04 playground

## The request path
curl / browser → **Nginx** (port 80) → **Uvicorn app** (127.0.0.1:8000) → back

| Term | Role | My example | At work (Java) |
| --- | --- | --- | --- |
| Web server | Faces the internet, handles HTTP(S) | Nginx | Nginx |
| Application server | Runs my code | Uvicorn (FastAPI) | Tomcat inside Spring Boot |
| Reverse proxy | Forwards requests to the app | Nginx `proxy_pass` | Nginx in front of Spring Boot |
| Process manager | Keeps the app alive | systemd | systemd / Docker / Kubernetes |

## Why Nginx in front
- Security: only Nginx is public. The app listens on 127.0.0.1 only.
- HTTPS in one place.
- Many apps on one server.
- Later: load balancing, caching, rate limiting.

## Why systemd
- Starts the app at boot (`enable`).
- Restarts it if it crashes (`Restart=always`).
- Collects logs (`journalctl`).

## What I built
- FastAPI app in `/opt/hello-api` with its own venv
- systemd unit: `/etc/systemd/system/hello-api.service`
- Nginx site: `/etc/nginx/sites-available/hello-api` → `proxy_pass http://127.0.0.1:8000`

## Key commands
```bash
python3 -m venv venv
./venv/bin/pip install fastapi uvicorn
systemctl daemon-reload
systemctl enable --now hello-api
systemctl status hello-api
systemctl kill hello-api        # it came back by itself = Restart=always works
nginx -t                        # ALWAYS test before reload
systemctl reload nginx
curl http://localhost/
tail -n 2 /var/log/nginx/error.log
```

## Break-it result
| Step | Result |
| --- | --- |
| `systemctl stop hello-api` | App down |
| `curl -i http://localhost/` | **502 Bad Gateway** |
| Nginx error log | `connect() failed (111: Connection refused) ... upstream "http://127.0.0.1:8000/"` |
| `systemctl start hello-api` | `{"status":"UP"}` again |

**Lesson:** 502 = Nginx is fine, the app (upstream) is down. Check the app first and read the logs.

## Connection to work
My team's deploy failed with `connection refused 127.0.0.1:5433` (Postgres). Same pattern: something tried to connect to a port and nothing was listening. First steps: check whether the service/container is running and read its logs.

## Lessons
- Paste long commands one at a time. Browser terminals can cut long pastes.

## Revision practical: 27 Dec 2026 (Killercoda) ✅
Rebuilt it for my hotspot: a small Python app on `127.0.0.1:8080` as `hotspot.service`, with Nginx on port 80 in front.
```ini
# /etc/systemd/system/hotspot.service
[Service]
ExecStart=/usr/bin/python3 /opt/hotspot/app.py
Restart=always
RestartSec=3
[Install]
WantedBy=multi-user.target
```
```nginx
# /etc/nginx/sites-available/hotspot  (symlinked into sites-enabled, default removed)
server { listen 80 default_server; location / { proxy_pass http://127.0.0.1:8080; } }
```
`nginx -t` → ok · `systemctl reload nginx` · `curl -s localhost` → `{"app":"hotspot","status":"UP"}` ✅
- **Restart=always in action:** I started the service before `app.py` existed → `activating (auto-restart)`, `status=2`. systemd retried every 3 s (**restart counter 73**) and started it by itself once I wrote the file.
- **Started ≠ ready:** the first status showed `running … 11ms ago` (too early), and the first curl after `reload` still got the old Welcome page (old workers). Check again after a moment.
