# Day 11 — Project: Spring Boot payments API in Docker
**Date:** Saturday, 12 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Project done

## Goal
Run my payments Spring Boot API (Day 9) inside a Docker container.

## Multi-stage build
| Stage | Base image | Job | In final image? |
|---|---|---|---|
| build | eclipse-temurin:25-jdk | Compile + make the jar | No |
| final | eclipse-temurin:25-jre | Run java -jar app.jar | Yes |

Final image has no compiler and no source code: smaller and safer.

## My Dockerfile
```dockerfile
FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN chmod +x mvnw && ./mvnw -q -B dependency:go-offline
COPY src src
RUN ./mvnw -q -B package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
RUN useradd --system --uid 1001 spring
USER spring
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## Key ideas
- Copy `pom.xml` before `src/` → dependency layer is cached, rebuilds are fast.
- `-p HOST:CONTAINER` maps ports; without it the app is unreachable.
- Env vars override `application.properties`: `-e SERVER_PORT=9090`. Secrets go in env vars, never in the image.
- Run as a non-root user (`USER spring`).
- `.dockerignore` keeps `target/`, `.git/` out of the build.
- Logs go to stdout: `docker logs -f payments`.
- Tags are versions (`payments:1.0`) → rollback = run the old tag.

## Commands I used
```bash
docker build -t payments:1.0 .
docker images payments
docker run -d --name payments -p 8080:8080 payments:1.0
docker logs -f payments
docker exec payments whoami
docker rm -f payments
docker run -d --name payments -e SERVER_PORT=9090 -p 9090:9090 payments:1.0
```

## Results
- Image size:
- /actuator/health:
- POST /api/payments:
- whoami inside container:

## Break it on purpose
| Break | Result | Lesson |
|---|---|---|
| No `-p` flag | Connection refused | Container ports are private until mapped |
| Same host port twice | "port is already allocated" | One host port, one app |
| Change code, rebuild | Dependency step `CACHED` | Layer caching: pom first, src last |
| Compile error | Build fails, no image | Bad code never becomes an image |
| Remove container, run again | Data gone (`[]`) | Need a database/volume |

## Connection to work
Our UAT server runs apps as containers (`docker ps`, `docker logs`). Now I know how those images are built.
