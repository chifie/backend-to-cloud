# Day 7 — Dockerfile
**Date:** Tuesday, 8 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab done ✅ (29 Dec 2026, on my hotspot project)

## Flow
Dockerfile → `docker build` → image → `docker run` → container

## Example (my hello-api)
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Instructions
| Instruction | Meaning |
| --- | --- |
| `FROM` | Base image |
| `WORKDIR` | Working folder inside the container |
| `COPY` | Copy files into the image |
| `RUN` | Run a command while building |
| `EXPOSE` | Document the app's port |
| `CMD` | Command that runs when the container starts |

- Inside a container the app listens on `0.0.0.0` so Docker can forward traffic in. `-p` controls what's reachable from outside.

## Layers and caching
- Each instruction = one layer. Unchanged layers are reused from cache.
- Copy `requirements.txt` **before** the code → code changes don't redo `pip install`.
- Rule: what changes least goes at the top.

## .dockerignore
```text
venv/
__pycache__/
.git/
.env
```
Smaller image, and secrets stay out.

## Small images
- `python:3.12-slim` instead of `python:3.12` → smaller, faster, fewer vulnerabilities.
- **Multi-stage build:** build in one stage (Maven + JDK), copy only the result (`.jar`) into a small runtime image. Important for Spring Boot.

## Commands
```bash
docker build -t hello-api:1.0 .
docker images
docker run -d --name api -p 8000:8000 hello-api:1.0
curl http://localhost:8000/health
docker logs api
```

## Connection to work
Every build creates new layers. Old images filled our UAT disk to 100%.
Cleanup tools: `docker system df`, `docker image prune`.

## Lab done: 29 Dec 2026 (revision practical, Fedora, wifi-hotspot-system)
No Dockerfile existed yet; `deploy/docker-compose.yml` only ran the database (`postgres:16-alpine`, volume `pgdata`, `restart: unless-stopped`).

### `backend/Dockerfile` (multi-stage)
```dockerfile
# ---------- Stage 1: build ----------
FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN chmod +x mvnw && ./mvnw -B dependency:go-offline
COPY src src
RUN ./mvnw -B package -DskipTests

# ---------- Stage 2: run ----------
FROM eclipse-temurin:25-jre
WORKDIR /app
RUN useradd -r -u 1001 spring
COPY --from=build /app/target/*.jar app.jar
USER spring
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```
- Copy `pom.xml` **before** `src` → the slow dependency download layer is cached until `pom.xml` changes.
- `-DskipTests`: tests need PostgreSQL and CI already runs them on every PR.
- Stage 2 has only the JRE + the jar: no JDK, Maven, library cache or source code.
- Runs as non-root user `spring`.

### `backend/.dockerignore`
`target/`, `.env` (keeps secrets out of the image!), `*.log`, `.idea/`, `.vscode/`

### Build
```bash
docker build -t hotspot-backend:dev backend
```
- 320 s first time; `dependency:go-offline` 130 s (cached next time).
- Both base images downloaded in parallel (BuildKit). Build context only 164 KB thanks to `.dockerignore`.
- Result: `hotspot-backend:dev` · content 176 MB · disk 598 MB. Base images stay in BuildKit's cache (not listed in `docker images`).

### Run + debugging
1st try: `--add-host=host.docker.internal:host-gateway -e DB_URL=…host.docker.internal…` → **`Connection refused`** from Flyway.
```bash
docker ps -a --filter name=hotspot --format "table {{.Names}}\t{{.Status}}\t{{.Networks}}"
# hotspot-api  Exited (1)  bridge
# hotspot-db   Exited (0)  deploy_default
```
Cause: the DB was stopped, and the API was on a different network. Fix: same network, reach the DB **by service name**:
```bash
docker start hotspot-db && docker rm hotspot-api
docker run -d --name hotspot-api --network deploy_default -p 127.0.0.1:8080:8080 \
  -e DB_URL=jdbc:postgresql://db:5432/hotspot hotspot-backend:dev
```
Result: Spring Boot 4.2.0 on Java 25, **PID 1**, started by `spring` · Flyway: schema version 4, up to date (data survived in the volume) · `Started HotspotApplication in 38.461 seconds` · `curl` → **HTTP 401** (Spring Security working).
- Inside a container, `localhost` = the container itself.
- Exit code 0 = finished OK; 1 = crashed.
- Containers on the same Docker network find each other by name (Docker DNS).

### Saved via PR
Branch `build/backend-dockerfile` → commit `build(docker): add multi-stage Dockerfile for backend` → PR #3 → required CI check ✅ (merge button stayed grey until then) → merged.
Lesson: push → PR → CI green → merge on GitHub → **then** `git pull`. Pulling before the merge gives `Already up to date`.
