# Day 7 — Dockerfile
**Date:** Tuesday, 8 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab pending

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
