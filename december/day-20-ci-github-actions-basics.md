# Day 20 — CI and GitHub Actions Basics
**Date:** Monday, 21 Dec 2026 (Week 4 · CI)
**Status:** Theory done (practical done together with Day 21)

## CI vs CD
| Term | Meaning | Kitchen example |
|---|---|---|
| Continuous Integration (CI) | Every push is built and tested automatically | Inspector at the kitchen door tastes every plate |
| Continuous Delivery | Tests pass → app is ready; a person presses the deploy button | Plate is ready, manager says "serve" |
| Continuous Deployment | Tests pass → app goes to production automatically | Plate goes straight to the customer |

CI checks · Delivery prepares · Deployment ships.
If CI fails, the code does not move forward.

## GitHub Actions — the parts
| Part | What it is |
|---|---|
| Workflow | A YAML file in `.github/workflows/` (e.g. `ci.yml`) — the instructions |
| Trigger (`on`) | When it starts: `push`, `pull_request` |
| Job | One whole task (e.g. `build`); a workflow can have several |
| Runner | The machine that runs the job: `runs-on: ubuntu-latest` (GitHub's, wiped after) or self-hosted (company server, files stay → disk can fill) |
| Steps | Ordered actions inside a job; one fails → the rest stop |

Two kinds of steps:
- `uses:` → a ready-made action (e.g. `actions/checkout@v4` brings my code to the runner)
- `run:` → my own terminal command (e.g. `./mvnw -B verify`, `ls -la`)

## Where things happen
- Write the workflow file locally (VS Code / nano) inside the project.
- `git push` as usual.
- GitHub runs it on its runner.
- Watch results on GitHub → repo → **Actions** tab (green ✅ / red ❌ + logs).

## Flow
push → trigger (`on`) → job starts on a runner → steps run in order → green or red.
