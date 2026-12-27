# Day 25: Putting Week 4 Together (CI Upgrade via PR + Status Badge)
**Date:** Sat–Sun, 26–27 Dec 2026 (Week 4 · CI)
**Status:** Done ✅ (PR #2 merged; required check passed in 53s; badge live)

## Goal
Use everything from Week 4 on one real task: fix the CI warnings on my project, the professional way.
- The warnings: `actions/checkout@v4` and `actions/setup-java@v4` run on **Node 20**, which GitHub deprecated → move to **v5**.
- These are versions of the **actions** (ready-made steps used with `uses:`), not of Java or Spring Boot. My app is untouched.
  - `actions/checkout` downloads my repo onto the runner.
  - `actions/setup-java` installs Java (Temurin 25) and sets up the Maven cache.

## Why the branch is called `chore/`
A **chore** = routine maintenance (like sweeping the house). Not a new feature (`feature/`), not a bug fix (`fix/`).
Examples: updating tool/library versions, `.gitignore`, cleaning unused files.

## Steps
```bash
cd ~/Desktop/PROJECTS/wifi-hotspot-system
git switch main && git pull && git switch -c chore/upgrade-actions

# 1) upgrade the actions (# as separator because the text contains /)
sed -i 's#actions/checkout@v4#actions/checkout@v5#; s#actions/setup-java@v4#actions/setup-java@v5#' .github/workflows/ci.yml
git diff                                    # 2 red (-v4), 2 green (+v5)
git add .github/workflows/ci.yml
git commit -m "chore(ci): upgrade checkout and setup-java to v5"   # 2 insertions, 2 deletions

# 2) replace the "CI enabled" line with a live badge (^ = line start, $ = line end)
sed -i 's#^CI enabled$#[![CI](https://github.com/chifie/wifi-hotspot-system/actions/workflows/ci.yml/badge.svg)](https://github.com/chifie/wifi-hotspot-system/actions/workflows/ci.yml)#' README.md
git add README.md && git commit -m "docs: add CI status badge to README"

git push -u origin chore/upgrade-actions
```
On GitHub: Create pull request → **All checks have passed** → Merge → Confirm → Delete branch.
```bash
git switch main && git pull && git branch -d chore/upgrade-actions
```

## What I saw on PR #2
- `wants to merge 2 commits` · `+3 -3`
- `CI / build (pull_request)` **Successful in 53s** with the **Required** label → my branch protection is working: this check must pass before merging.

## Badge
Markdown image inside a link: `[![CI](…/badge.svg)](…/ci.yml)`. GitHub draws it from the workflow: green **passing** / red **failing**. Clicking it opens the Actions page.

## Conventional commits used
`chore(ci): …` (maintenance, scope = ci) · `docs: …` (documentation). One commit = one job.

## Extra things I learned today
- **Sandbox** = a test copy of a real system (e.g. a payment gateway's test server). Same API, no real money. "Tested on sandbox" = tried there before production. Only the **base URL + keys** change between sandbox and production.
- **API secrets** never go in code, frontend, apps or public repos → environment variables.
- **Idempotency-Key** on payment POSTs stops a customer being charged twice when a request is retried.
- **Jenkins vs GitHub Actions:** both are CI/CD. Jenkins = you install and run it on your own server (common in banks/big companies). GitHub Actions = runs on GitHub, just a `.yml` file → best fit for a startup.
