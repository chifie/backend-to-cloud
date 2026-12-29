# Day 27: What is CD? (Week 5 starts)
**Date:** Monday, 28 Dec 2026 (Week 5 · CD)
**Status:** Theory done ✅

## CI vs CD
- **CI** proves the code is healthy (build + tests on every push/PR).
- **CD** takes that healthy code all the way to a server so people can use it.

## Continuous Delivery vs Continuous Deployment
| | What happens | Kitchen picture |
|---|---|---|
| **Delivery** | Pipeline prepares everything; a person presses the final "go to production" button | Food is on the table, someone says "let's eat" |
| **Deployment** | No button: green tests go straight to production | Food goes on plates the moment it's cooked |

For my hotspot: **delivery**. Staging can go automatically; production waits for my approval. Good for fintech: a human checks before real money/customers are affected.

## The CD pipeline I'm building this week
1. CI: build + tests
2. Build the Docker image
3. Scan it (Trivy) and stop on serious vulnerabilities
4. Push to **GHCR** (GitHub's image registry)
5. SSH into the server → pull the new image → restart

Also this week: Spring profiles/env vars per environment, versioning (tags, releases), rollback, backups + restore test.
