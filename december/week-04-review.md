# Week 4 Review: 21 to 27 Dec 2026 (Day 26)
**Date:** Sunday, 27 Dec 2026
**Status:** Done ✅

## Topics completed
- Day 20: CI basics, GitHub Actions (workflows, jobs, steps, runners) ✅
- Day 21: secrets, `cache: maven`, matrix, service containers → first CI green on my project ✅
- Day 22: JUnit 5 (Arrange, Act, Assert; unit vs integration; broke a test on purpose) ✅
- Day 23: branching strategy, pull requests, branch protection on `main` ✅
- Day 24: server performance (`free -h`, `uptime`, `nproc`, `top`, `docker stats`, `df -h`) ✅
- Day 25: CI actions v4 → v5 through a PR, CI status badge ✅

## The week in four lines
1. **CI** = every push/PR, GitHub builds the project and runs the tests. Red = stop.
2. **Branching** = work on a branch → PR → CI passes → merge. `main` is protected.
3. **JUnit** = tests prove the code does what it should (e.g. too many requests → **429 Too Many Requests**).
4. **Performance** = RAM (`free -h`, read `available`), load (`uptime` ÷ cores), who eats CPU (`top`, `docker stats`), disk (`df -h`).

## What I built
- `.github/workflows/ci.yml` on my hotspot project: Java 25, Maven cache, PostgreSQL service container, secret `DB_PASSWORD`
- Branch protection on `main`: PR required + `build` check **Required**
- Two real PRs merged with green CI (README payments section, actions v5 + badge)
- Found and stopped 6 background containers eating ~57% CPU

## What I can now explain without notes
- Why CI goes red and how that protects `main`
- `feature/` vs `fix/` vs `docs/` vs `chore/`, and conventional commits
- Failure vs Error in test results
- Why small `free` RAM is not a problem (buff/cache) and why load must be compared with cores
- Sandbox vs production; Jenkins vs GitHub Actions

## Errors I hit and how I fixed them
- fail2ban socket error → asked too early; `systemctl status` showed it was running
- `qdbus: command not found` → used `dbus-send` instead
- WhatsApp rejected `.webm` → converted to MP4 with `ffmpeg`
- "started" ≠ "ready" (fail2ban, systemd at 11 ms, Nginx reload) → check again after a moment

## Am I on schedule?
- Notes up to date through Day 26. Week 1 practicals completed (23 & 27 Dec).
- Revision practicals continue: Week 2 (28–29 Dec), Week 3 (30–31 Dec).

## Focus for Week 5 (28 Dec – 3 Jan)
- CD: build image, scan (Trivy), push to GHCR, deploy over SSH, staging vs production, versioning, rollback
- Get a VPS (Oracle Always Free) → finally do HTTPS
