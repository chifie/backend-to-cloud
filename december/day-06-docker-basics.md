# Day 6 — Docker Basics
**Date:** Monday, 7 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab done ✅ (28 Dec 2026, revision on Killercoda)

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

## Lab done: 28 Dec 2026 (revision practical, Killercoda Ubuntu 24.04)
```bash
docker run hello-world          # pulled image from Docker Hub → container printed a message → exited
docker ps -a                    # STATUS Exited (0) = finished OK; random name: elated_newton
docker run -d --name web -p 8080:80 nginx
docker ps && curl -s localhost:8080 | head -4   # Up · 0.0.0.0:8080->80/tcp · web · "Welcome to nginx!"
docker logs web                 # startup + my curl: 172.17.0.1 "GET / HTTP/1.1" 200 896 "curl/8.5.0"
docker exec -it web bash        # prompt became root@887f658a614e (= container ID)
cat /etc/os-release | head -2   # Debian GNU/Linux 13 (trixie) inside, Ubuntu on the server
exit
docker stop web && docker rm web
docker rm elated_newton && docker images   # hello-world 10.1kB · nginx 164MB
```
**What I learned**
- `:latest` is the **tag** (version) used when none is given.
- Each `Pull complete` line = one **layer**. Images are built in layers like a cake; shared layers download once.
- `-d` runs in the background · `--name` gives my own name · `-p HOST:CONTAINER` maps ports.
- `172.17.0.1` = the server as seen from inside the container (Docker's internal network, `docker0`).
- **Security:** `0.0.0.0:8080` is open to the world and Docker bypasses ufw → use `-p 127.0.0.1:8080:80` for anything private (e.g. databases).
- `stop` = switch off (can `docker start` again) · `rm` = delete container · `rmi` = delete image.
- Deleting containers keeps the images (the "CD" stays on the shelf) → next `docker run` starts instantly.
