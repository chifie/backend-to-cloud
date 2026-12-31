# Day 30: Environments and approvals
**Date:** Thursday, 31 Dec 2026 (Week 5 · CD) · done 1 Jan 2027
**Status:** Done ✅ (PR #8) · first production approval pending

## Why environments?
| Environment | What it is | Who sees it | Deploys |
|---|---|---|---|
| **staging** | Practice copy of the system | The team only | Automatically after every merge to main |
| **production** | The real system customers use | Customers | Only after a human approves |

A mistake in production touches real people and real money (think Pamoja Pesa). So production gets a gate: the pipeline **stops and waits** until a reviewer clicks **"Approve and deploy"**.

On GitHub, an **Environment** is a named target that can have:
- **protection rules**: required reviewers, wait timer, allowed branches
- **its own secrets**: e.g. a different server IP and SSH key for staging and production

## Pipeline now
```
build (tests) → docker (Trivy gate + push GHCR) → deploy-staging (auto) → deploy-production (waits for approval)
```
Deploy steps are `echo` placeholders until I have a server (Oracle Cloud). Then they become SSH + `docker compose pull && docker compose up -d`.

## Creating the environments (one command, GitHub CLI)
```
gh api -X PUT repos/chifie/wifi-hotspot-system/environments/staging
gh api -X PUT repos/chifie/wifi-hotspot-system/environments/production \
  --input - <<< '{"reviewers":[{"type":"User","id":<my-user-id>}]}'
```
- `gh api` talks to the GitHub REST API from the terminal.
- `PUT .../environments/<name>` creates (or updates) an environment.
- `reviewers` needs a numeric user ID → `$(gh api user --jq .id)`.
- Result: `created: staging`, `created: production (rules: required_reviewers)`.

Same thing in the browser: Settings → Environments → New environment → Required reviewers.

## Workflow jobs (file: [`files/ci-environments.yml`](files/ci-environments.yml))
```yaml
deploy-staging:
  needs: docker
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  environment: staging
  ...
deploy-production:
  needs: deploy-staging
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  environment: production
  ...
```
| Key | Meaning |
|---|---|
| `environment: production` | Job runs "inside" that environment → its rules and secrets apply |
| `needs: deploy-staging` | Production only after staging succeeded |
| `if: ... main` | Deploy jobs only on push to main; on PRs they show as **Skipped** |

## What I saw
- PR #8: `build` ✅, `docker` ✅, `deploy-staging` and `deploy-production` **Skipped** (correct, it's a PR).
- After merge: `deploy-staging` runs alone; `deploy-production` shows **Waiting** with a yellow **Review deployments** box.
- Approve: Actions → the run → Review deployments → tick production → Approve and deploy.
- A waiting deployment stays open for up to 30 days, so it can be approved later.

## Self-test
- [ ] Difference between staging and production
- [ ] Why does staging deploy automatically but production doesn't?
- [ ] What does `environment:` add to a job?
- [ ] Why are deploy jobs skipped on PRs?
- [ ] Where would the staging and production server IPs live? (environment secrets)
