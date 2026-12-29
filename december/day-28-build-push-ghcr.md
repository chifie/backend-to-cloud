# Day 28: Build the Image in CI and Push to GHCR
**Date:** Tuesday, 29 Dec 2026 (Week 5 · CD)
**Status:** Done ✅ (PR #4 merged; image published to GHCR)

## The problem
I built `hotspot-backend:dev` by hand on my laptop. A server can't reach it there, and I'd have to remember to rebuild every version.
**Fix:** every merge to `main` → GitHub Actions builds the image and pushes it to a registry automatically.

## Key ideas
| Idea | Meaning |
|---|---|
| **Registry** | A store for images. Docker Hub is one; **GHCR** = GitHub Container Registry, next to my code |
| **Image name** | `ghcr.io/chifie/hotspot-backend` = registry / owner / image |
| **Tags** | `latest` = newest · commit **SHA** = exactly which code is inside → used for **rollback** |
| **`GITHUB_TOKEN`** | Temporary password GitHub gives every run. With `packages: write` it can push. No extra secret needed |
| **Only on `main`** | PRs only test; images are pushed after merge, so nothing untested reaches the registry |

## The new `docker` job in `.github/workflows/ci.yml`
```yaml
  docker:
    needs: build
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          context: backend
          push: true
          tags: |
            ghcr.io/chifie/hotspot-backend:latest
            ghcr.io/chifie/hotspot-backend:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```
| Line | Why |
|---|---|
| `needs: build` | Wait for tests. Tests fail → no image |
| `if: … push … main` | Run only after merge; on PRs it shows **skipped** |
| `permissions: packages: write` | Allow writing to GHCR (`contents: read` to read code) |
| `checkout` | Get the code + Dockerfile onto the runner |
| `login-action` + `GITHUB_TOKEN` | Log in to GHCR |
| `setup-buildx-action` | Turn on BuildKit (parallel stages) |
| `build-push-action`, `context: backend` | Same as my `docker build … backend`, then `push: true` |
| `cache-from/to: type=gha` | Keep layers in the Actions cache → next build skips the slow dependency download |

## What happened
- Branch `ci/docker-publish` → commit `ci: build and push backend image to GHCR` → **PR #4**
- On the PR: `build` ✅ 56 s · `docker` **skipped** (by design)
- Merged normally (no admin bypass) → run on `main`: `build` ✅ ~49 s → `docker` ✅ **1 m 59 s**
- Image: `ghcr.io/chifie/hotspot-backend` with tags `latest` and `f3bcbd02f6380e80ad5bfc5ed3cc1e3afee70bd2`
- `docker pull ghcr.io/chifie/hotspot-backend:latest` worked without login → the package is public (fine for a portfolio; no secrets inside thanks to `.dockerignore`). Visibility: GitHub → Packages → Package settings.

## My pipeline now
```
PR → build (tests) ✅ → merge → build ✅ → docker → ghcr.io/chifie/hotspot-backend:latest 📦
```
**Next:** deploy this image to a server over SSH (needs the VPS).
