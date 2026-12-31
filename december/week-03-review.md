# Week 3 Review — Compose and JPA
**Dates:** 14–20 Dec 2026
**Revision practicals:** 30–31 Dec 2026 (done together on 31 Dec)

## Recap
| Day | Date | Topic | Key lesson | My rating (1-3) |
|---|---|---|---|---|
| 13 | 14 Dec | Docker Compose | One YAML file, one command for all containers | |
| 14 | 15 Dec | Volumes, networks, GHCR | Volumes keep data; services find each other by name | |
| 15 | 16 Dec | Spring Data JPA + PostgreSQL | Repository interfaces instead of hand-written SQL | |
| 16 | 17 Dec | Flyway + validation | Schema changes as versioned migrations | |
| 17 | 18 Dec | Server troubleshooting | Symptom → logs → real error → fix → retest | |
| 18 | 19 Dec | CRUD + Compose behind Nginx | Only Nginx is public; backend stays hidden | |
| 19 | 20 Dec | Docker on a server | Same compose file runs on a VPS | |

## Revision practicals (hotspot project)
- **30 Dec (done 31 Dec): Compose** ✅
  - Backend added next to Postgres in `deploy/docker-compose.yml`.
  - DB port bound to `127.0.0.1`, `pg_isready` healthcheck, `depends_on: service_healthy`.
  - Result: Flyway on `db:5432`, Spring started in 70 s, HTTP 401. PR #5.
- **31 Dec: Nginx in front of Compose + troubleshooting** ✅
  - Nginx service on `127.0.0.1:8088`, `proxy_pass http://backend:8080`, backend port removed.
  - HTTP 000 → logs showed `Permission denied` on `default.conf` → SELinux → `:ro,Z` → HTTP 401. PR #6.
- **Week 3 revision complete ✅**

## Self-test
- [ ] Difference between `depends_on` alone and `condition: service_healthy`
- [ ] What `${DB_URL:default}` means in `application.properties`
- [ ] Why `localhost` fails inside a container
- [ ] `8080/tcp` vs `127.0.0.1:8088->80/tcp` in `docker ps`
- [ ] What HTTP 000, 502 and 401 each tell you
- [ ] What `:Z` on a volume does on Fedora
- [ ] Does `docker compose down` delete database data? (No, only `down -v`)

## What went wrong (and fixes)
- Old `hotspot-api` from `docker run` clashed with Compose's name → `docker rm -f hotspot-api`.
- Spring took 70 s instead of 38 s → low RAM (8 GB with a mobile app running). Plan: add a second 8 GB DDR4 SODIMM (slot 2 is empty).
- Nginx HTTP 000 → SELinux denied the mounted config → `:Z`.

## Weak spots to repeat
-

## Next
Week 5 night topics: Trivy image scanning, deploy over SSH (Oracle Cloud, 1 Jan), environments, versioning, rollback.
