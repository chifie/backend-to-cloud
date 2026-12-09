# Day 6 — Docker Basics
**Date:** Monday, 7 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab pending

## The problem Docker solves
"It works on my machine." Docker packs the app **plus everything it needs** into one box that runs the same everywhere.

## Image vs container
| | Image | Container |
| --- | --- | --- |
| What | Read-only blueprint (app + dependencies) | A running copy of an image |
| Like | A class in Java | An object (instance) |
| Example | `nginx:latest` | One Nginx running on port 8080 |

One image → many containers.

## Container vs VM
| | VM | Container |
| --- | --- | --- |
| Has its own | Full OS + kernel | Only the app + libraries, shares the host kernel |
| Size | GBs | MBs |
| Starts in | Minutes | Seconds |
| Used for | Isolating whole servers | Packaging and shipping apps |

## Everyday commands
| Command | What it does |
| --- | --- |
| `docker run -d --name web -p 8080:80 nginx` | Start a container in the background; host port 8080 → container port 80 |
| `docker ps` / `docker ps -a` | List running / all containers |
| `docker logs web` | Read the container's logs |
| `docker exec -it web bash` | Open a shell inside the container |
| `docker stop web` / `docker rm web` | Stop / delete the container |
| `docker images` | List downloaded images |

## Connection to work
Godfrey ran `docker ps -a ... | grep db` and `docker logs --tail 80 supabase-db`:
is the DB container running, and what do its last 80 log lines say? Same method as Nginx troubleshooting.
