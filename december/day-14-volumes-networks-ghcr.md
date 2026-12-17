# Day 14 — Docker Volumes, Networks and GHCR
**Date:** Tuesday, 15 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Lab pending

## Containers are disposable
Data written inside a container is lost on `docker rm`. Data that must survive goes in a volume or a bind mount.

## Named volume vs bind mount
| | Named volume | Bind mount |
|---|---|---|
| Syntax | `-v dbdata:/var/lib/postgresql/data` | `-v $(pwd)/site:/usr/share/nginx/html` |
| Data lives | Managed by Docker (`/var/lib/docker/volumes/`) | A folder I choose on the host |
| Best for | Databases, production data | Development, config, live-editing |
| Survives `docker rm` | Yes | Yes |
| Deleted by | `docker volume rm` / `compose down -v` | Deleting the folder |

Commands: `docker volume ls`, `docker volume inspect <name>`, `docker volume rm <name>`.
Fedora: bind mounts need `:z` (SELinux), otherwise 403 Forbidden.

## Networks
- User-defined network → containers find each other by **container name** (built-in DNS).
- Default `bridge` network → names don't work, only IPs.
- Containers on different networks can't talk → security boundary.
- Commands: `docker network create` / `connect` / `inspect` / `rm`.
- Compose creates a network automatically (that's why `db:5432` works).

## Registries and GHCR
- Registry = storage for images (like GitHub for code). Docker Hub is the default; GHCR = `ghcr.io` (GitHub).
- Name format: `ghcr.io/<github-user>/<image>:<tag>` → `ghcr.io/chifie/my-site:1.0`
- `docker tag` gives an image its registry name.
- Login with a Personal Access Token (classic, `write:packages`), never the password.
- Use version tags (`1.0`, `1.1`), not only `latest` → rollback possible.

## Lab commands
```bash
docker volume create dbdata
docker run -d --name db -e POSTGRES_PASSWORD=... -v dbdata:/var/lib/postgresql/data postgres:17
docker run -d --name web -p 8082:80 -v "$(pwd)":/usr/share/nginx/html:ro,z nginx
docker network create labnet
docker network connect labnet db
docker run --rm --network labnet postgres:17 pg_isready -h db
docker build -t my-site:1.0 .
docker login ghcr.io -u chifie
docker tag my-site:1.0 ghcr.io/chifie/my-site:1.0
docker push ghcr.io/chifie/my-site:1.0
docker pull ghcr.io/chifie/my-site:1.0
```

## Lab results (fill in after the lab)
- Volume (delete container, data still there):
- Bind mount (edit file, change shows instantly):
- Network (`pg_isready -h db` with vs without labnet):
- GHCR push and pull:

## Connection to work
Servers get new versions this way: CI builds the image → pushes to a registry → the server pulls the tag.
