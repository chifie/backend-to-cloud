# Day 13 — Docker Compose
**Date:** Monday, 14 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Lab done ✅ (revision, 31 Dec 2026)

## What Compose is
One YAML file (`compose.yaml`) describes several containers; one command starts them all: `docker compose up -d`.
Without Compose: many long `docker run` commands + manual networks. With Compose: one file in git, one command.

## compose.yaml keys
| Key | What it does | Example |
|---|---|---|
| `services` | One entry per container | `app`, `db` |
| `image` / `build` | Use an image or build from a Dockerfile | `image: postgres:17` |
| `ports` | HOST:CONTAINER | `"8080:8080"` |
| `environment` | Env vars in the file | `TZ: Africa/Dar_es_Salaam` |
| `env_file` | Env vars from a file (secrets) | `.env` |
| `depends_on` | Start order | app waits for db |
| `healthcheck` | Command that says "I'm ready" | `pg_isready` |
| `volumes` | Keep data after containers are removed | `dbdata:/var/lib/postgresql/data` |

## Example compose.yaml
```yaml
services:
  db:
    image: postgres:17
    env_file: .env
    volumes:
      - dbdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10

  adminer:
    image: adminer
    ports:
      - "8081:8080"
    depends_on:
      db:
        condition: service_healthy

volumes:
  dbdata:
```

## Key lessons
- **Service name = hostname.** Containers reach each other by name: `db:5432`. Inside a container, `localhost` means the container itself.
- **`depends_on` alone** waits only for "started". **`condition: service_healthy`** waits for "ready" (healthcheck passes).
- **`.env` holds secrets** → add `.env` to `.gitignore`, commit `.env.example` with fake values.
- **`$$`** in compose.yaml = leave the variable for the container to fill in.
- YAML: spaces only, never tabs.

## Commands
| Command | What it does |
|---|---|
| `docker compose config` | Validate the file |
| `docker compose up -d` | Create and start everything |
| `docker compose ps` | Status + health of each service |
| `docker compose logs -f db` | Live logs for one service |
| `docker compose exec db psql -U <user> -d <db>` | Open psql inside the db container |
| `docker compose down` | Remove containers, **keep** volumes |
| `docker compose down -v` | Also delete volumes → **data gone** |

## Break it on purpose
| Break | Result | Lesson |
|---|---|---|
| Tab in YAML | `docker compose config` error | Spaces only |
| No healthcheck / condition | App starts before db is ready | "started" ≠ "ready" |
| `down -v` then `up -d` | Tables gone | `-v` deletes data forever |
| `git status` | `.env` not listed | `.gitignore` protects secrets |

## Connection to work
"Connection refused 127.0.0.1:5433" = an app looking for the database on `localhost` instead of the right host/service name.

## Lab done — revision 31 Dec 2026 (hotspot project)
Added the backend to `deploy/docker-compose.yml` next to Postgres:
- `db`: `postgres:16-alpine`, volume `pgdata`, port `127.0.0.1:5432:5432` (was `5432:5432`, open to the network).
- `healthcheck` on db: `pg_isready -U hotspot -d hotspot` every 5 s.
- `backend`: `build: ../backend`, env `DB_URL=jdbc:postgresql://db:5432/hotspot`, `DB_USER`, `DB_PASSWORD=<dev-password>`.
- `depends_on: db: condition: service_healthy` → backend waits until the DB is *ready*, not just started.

Commands:
- `grep -rn '\${' backend/src/main/resources/` → list the env vars Spring reads (`${NAME:default}`).
- `docker compose -f deploy/docker-compose.yml config --quiet` → check the YAML without starting anything.
- `docker rm -f hotspot-api` → remove the old `docker run` container (name clash).
- `docker compose -f deploy/docker-compose.yml up -d && ... ps`

Result: db `Healthy` (13 s), api started after it, Flyway connected to `db:5432`, `Started in 70 s`, `curl` → HTTP 401.
Lesson: started ≠ ready (container "Started" at 11 s, Spring ready at 70 s; slower with low RAM).
Merged as PR #5 (`build/compose-backend`).
