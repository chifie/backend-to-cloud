# Day 18 — Spring Boot CRUD API + PostgreSQL in Docker Compose, behind Nginx
**Date:** Saturday, 19 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Practical done ✅ (revision, 31 Dec 2026)

## CRUD over REST
| Action | HTTP | URL | Success |
|---|---|---|---|
| Create | POST | /api/items | 201 Created |
| Read all / one | GET | /api/items, /api/items/{id} | 200 OK |
| Update (whole object) | PUT | /api/items/{id} | 200 OK |
| Partial update | PATCH | /api/items/{id} | 200 OK |
| Delete | DELETE | /api/items/{id} | 204 No Content |

- Not found → 404. Duplicate (e.g. same name) → 409. Bad input → 400.
- PUT sends the whole object; PATCH sends only the fields that change.

## Soft delete
Money systems rarely erase rows (old sales/transactions point to them).
Set `active = false` instead: hidden from lists, kept for history and reports.

## Dirty checking (JPA)
Inside a `@Transactional` method, changing a field on an entity you loaded is saved automatically when the transaction ends → no `save()` needed.

```java
@Transactional
public ItemResponse update(long id, ItemRequest request) {
    Item item = repository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    item.update(request.name(), request.price());
    return ItemResponse.from(item);   // no save()
}
```

## Full stack in Compose
```
Browser / curl  →  nginx (8088)  →  app (8080, private)  →  db (5432)
```
- Only Nginx publishes a port → nobody can skip Nginx and hit the app directly.
- Service names = hostnames: app uses `db:5432`, Nginx uses `app:8080`.
- Env vars override application.properties: `SPRING_DATASOURCE_URL` → same jar works on the laptop (`localhost`) and in Compose (`db`).
- Secrets live in `.env`; `${POSTGRES_PASSWORD}` in compose.yaml reads from it.
- `depends_on` + `condition: service_healthy`: app waits for a healthy DB; Flyway migrates on app start.
- `restart: unless-stopped` brings containers back after a crash or reboot.

## Nginx as a container
- Official `nginx:alpine` image + my config bind-mounted to `/etc/nginx/conf.d/default.conf` (`:ro,z` on Fedora).
- Config:
```nginx
server {
    listen 80;
    location / {
        proxy_pass http://app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

## Commands
```bash
docker compose config            # validate
docker compose up -d --build     # build app image + start all
docker compose ps                # status / health
docker compose logs -f app       # app logs
docker compose stop app          # → 502 through Nginx
docker compose start app         # back to 200
docker compose down              # remove containers, keep data (NOT -v)
```

## Practical (Killercoda, ~20 min)
Nginx in front of `traefik/whoami` with Compose:
- curl through Nginx → see `X-Forwarded-For` / `X-Real-Ip` headers
- app port not published → direct call fails
- `docker compose stop app` → 502; `start` → fixed

## Next
On a VPS: same compose.yaml + real HTTPS. Then CI with GitHub Actions (Week 4).

## Practical done — revision 31 Dec 2026 (hotspot project)
- `deploy/nginx/default.conf`: `listen 80`, `proxy_pass http://backend:8080`, headers `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`.
- New `nginx` service: `nginx:1.27-alpine`, port `127.0.0.1:8088:80` (host Nginx from Week 1 may hold port 80), config mounted read-only.
- Backend `ports` removed → reachable only inside the Compose network. `ps` shows `8080/tcp` with no `->` = EXPOSE only, not published.

### Troubleshooting: SELinux
- Symptom: `curl :8088` → HTTP 000 (nobody answering).
- Logs: `docker logs --tail 3 hotspot-nginx` → `open() "/etc/nginx/conf.d/default.conf" failed (13: Permission denied)`.
- Cause: Fedora SELinux blocks containers from reading host files without the right label.
- Fix: volume option `:ro,Z` → Docker relabels the file for the container.
- Retest: `curl :8088` → HTTP 401 ✅; `curl :8080` → 000 (backend hidden) ✅.
- Method: symptom → logs → real error → fix → retest.

Merged as PR #6 (`build/compose-nginx`).
