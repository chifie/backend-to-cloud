# Day 21 — GitHub Actions: Secrets, Caching, Matrix, Service Containers
**Date:** Tuesday, 22 Dec 2026 (Week 4 · CI)
**Status:** Done ✅ — first CI run green (1m 9s)

## Secrets
- Passwords never go in code. Store them in GitHub: repo → Settings → Secrets and variables → Actions → New repository secret.
- Use in a workflow: `${{ secrets.DB_PASSWORD }}`
- Hidden in logs (shown as `***`). Reason: security.

## Caching
- Every run gets a brand-new, empty runner → Maven downloads all libraries again (slow).
- `cache: maven` (or `cache: npm` for Node) saves them after the first build → later builds reuse them → faster.
- Like keeping sugar in the cupboard instead of going to the shop every morning.
- Maven = Java's dependency tool; npm = Node's.

## Matrix
- Run one job on several versions at the same time (e.g. Java 21 and Java 25).
- My project uses Java 25 only → not needed yet.

## Service containers
- Tests need PostgreSQL, but the runner is empty.
- `services:` starts a Postgres container before the steps (like Docker Compose inside GitHub); removed after.

## My CI workflow (`.github/workflows/ci.yml`)
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_DB: hotspot
          POSTGRES_USER: hotspot
          POSTGRES_PASSWORD: ${{ secrets.DB_PASSWORD }}
        ports:
          - 5432:5432
        options: --health-cmd pg_isready --health-interval 5s --health-retries 10
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 25
          cache: maven
      - run: chmod +x mvnw && ./mvnw -B verify
        env:
          DB_URL: jdbc:postgresql://localhost:5432/hotspot
          DB_USER: hotspot
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
```

## Key lines
- `working-directory: backend` → backend lives in a subfolder of the repo.
- The app reads `DB_URL`, `DB_USER`, `DB_PASSWORD` from env vars (with dev defaults) → no code change needed for CI.
- Flyway creates the tables in CI's Postgres; `ddl-auto=validate` checks them.

## What I did
1. `mkdir -p .github/workflows` in the project root (branch `main`)
2. Wrote `ci.yml` with nano
3. Added secret `DB_PASSWORD` on GitHub
4. `git add` → `git commit -m "Add CI workflow"` → `git push`
5. Actions tab: CI #1 → in progress → ✅ green in 1m 9s

## Next
Push a small change and compare build time (cache). Then: JUnit tests in CI (Week 4).
