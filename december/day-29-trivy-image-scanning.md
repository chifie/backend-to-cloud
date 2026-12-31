# Day 29: Image scanning with Trivy
**Date:** Wednesday, 30 Dec 2026 (Week 5 · CD) · done 1 Jan 2027
**Status:** Done ✅ (PR #7: Trivy gate in CI, Tomcat CVE fixed)

## Why scan an image?
My image is not only my code. `hotspot-backend` also carries:
- a small Linux (Ubuntu, from `eclipse-temurin:25-jre`)
- Java itself
- every library in `app.jar` (Spring, Jackson, the Postgres driver and all their dependencies)

Some of these have publicly known security holes. Each one has an ID like `CVE-2024-12345` and a severity: **LOW, MEDIUM, HIGH, CRITICAL**.

**Trivy** opens the image layer by layer, lists everything inside, and compares it with a database of known CVEs. Like an airport bag scanner.

## Where it goes in the pipeline
```
build (tests) → build image → Trivy scan → push to GHCR
                                  ↓ CRITICAL found
                                pipeline stops, bad image never published
```

## Reading a Trivy table
| Column | Meaning |
|---|---|
| Library | Package with the problem (OS package or Java jar) |
| Vulnerability | CVE ID |
| Severity | LOW / MEDIUM / HIGH / CRITICAL |
| Installed Version | What my image has |
| Fixed Version | Upgrade to this to fix it (empty = no fix exists yet) |

Fix options: update the base image (`docker pull` + rebuild), bump a dependency in `pom.xml`, or accept the risk if no fix exists.

## Local scan (laptop)
```
docker run --rm --security-opt label=disable \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v trivy-cache:/root/.cache \
  aquasec/trivy:latest image --timeout 15m --severity HIGH,CRITICAL hotspot-backend:dev
```
| Part | Why |
|---|---|
| `docker run --rm` | Run Trivy as a container, no install, removed after |
| `--security-opt label=disable` | Fedora SELinux would block access to the Docker socket |
| `-v /var/run/docker.sock:...` | Lets Trivy see my local images |
| `-v trivy-cache:/root/.cache` | Keeps the downloaded databases for next time |
| `--severity HIGH,CRITICAL` | Show only the serious ones |
| `--timeout 15m` | Default is 5 min; not enough on first run |

### What went wrong (troubleshooting)
- First run downloaded two databases: CVE DB (150 MB) and **Java DB (976 MB)**, about 4 minutes.
- Then: `FATAL ... context deadline exceeded`. The default **5-minute timeout** ran out while it was still scanning a layer.
- Trivy's own `WARN` line said: provide a higher timeout. Fix: `--timeout 15m`. The databases were already cached, so the rerun skips the download.
- The repeating "100%" lines are just a progress bar redrawing in a narrow terminal.

## Trivy in CI (hotspot repo)
New `docker` job, file ready in [`files/ci-trivy.yml`](files/ci-trivy.yml):
1. Build the image with `load: true` (kept locally, not pushed).
2. `actions/cache` keeps Trivy's databases between runs.
3. **Report step**: HIGH + CRITICAL table, `--exit-code 0` (never fails, just shows).
4. **Gate step**: `--severity CRITICAL --ignore-unfixed --exit-code 1` → fails the job only for CRITICAL issues that have a fix.
5. Login + push to GHCR **only on main** and only if the gate passed.

The job now also runs on pull requests (scan only, no push), so problems show up before merge.

| Flag | Meaning |
|---|---|
| `--exit-code 1` | Return failure if anything matches → the step goes red |
| `--ignore-unfixed` | Skip CVEs with no fix yet (nothing I can do about them) |
| `--skip-db-update` / `--skip-java-db-update` | Gate reuses the DBs the report step just downloaded |
| `aquasec/trivy:0.77.0` | Pinned version, not `latest`, so CI doesn't change by surprise |

### Apply it (on the laptop)
```
cd ~/Desktop/PROJECTS/wifi-hotspot-system && git switch main && git pull && git switch -c ci/trivy-scan
curl -fsSL -o .github/workflows/ci.yml https://raw.githubusercontent.com/chifie/backend-to-cloud/main/december/files/ci-trivy.yml
git add .github/workflows/ci.yml && git commit -m "ci: scan image with Trivy before pushing to GHCR" && git push -u origin ci/trivy-scan
```
Then open the PR, watch the `docker` job's Trivy steps, merge when green.

## Results (1 Jan 2027)
### Laptop (`hotspot-backend:dev`, old image)
- Last table: Go `stdlib` v1.27.3, **5 HIGH, 0 CRITICAL**, fixed in 1.27.5 (inside the base image, not my code). Fix later: rebuild with `docker build --pull` when eclipse-temurin publishes a new image.

### CI, first run: the gate did its job ❌ → ✅
- Report: OS (Ubuntu) 6 HIGH (glibc, shadow-utils), `app.jar` **1 CRITICAL**, Go stdlib 5 HIGH.
- CRITICAL: `tomcat-embed-core` 11.0.27, **CVE-2026-118028**, fixed in 11.0.29.
- Gate failed → login + push to GHCR **skipped**. On main, this image would never have been published.
- Why the laptop said 0 CRITICAL: it scanned an older image, and I only looked at the last table.

### Fix
Spring Boot lets you override a managed dependency version with a property in `pom.xml`:
```xml
<properties>
    <java.version>25</java.version>
    <tomcat.version>11.0.29</tomcat.version>
</properties>
```
Commit: `fix(deps): bump embedded Tomcat to 11.0.29 (CVE-2026-118028)`.
Second run: `build` ✅ (tests pass on new Tomcat), `docker` ✅ (gate passed, push skipped because it's a PR).

### Lessons
- A scan gate turns "we hope it's safe" into a rule the pipeline enforces.
- Always read **every** table in a Trivy report (OS, jar, binaries), not just the last one.
- Most fixes are a version bump, not code changes.

## Self-test
- [ ] What is a CVE?
- [ ] Why scan before push, not after?
- [ ] What does `--exit-code 1` do in CI?
- [ ] Why `--ignore-unfixed` on the gate?
- [ ] Why pin `0.77.0` instead of `latest`?
- [ ] What caused `context deadline exceeded`, and the fix?
