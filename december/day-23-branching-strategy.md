# Day 23: Branching Strategy, Pull Requests and Branch Protection
**Date:** Friday, 25 Dec 2026 (Week 4 · CI)
**Status:** Done ✅ (first PR merged with CI green; `main` is now protected)

## The idea (simple)
`main` is the house I live in: always working code. I don't break walls inside it.
- **Branch** = a side room for experiments. If I break something there, `main` is safe.
- **Pull Request (PR)** = asking to join my work into `main`.
- **CI** = the inspector. Runs my tests on the PR before it can join.
- **Branch protection** = the rule at the door: nothing enters `main` without a PR and green tests.

> Work on the side → ask → get checked → merge.

## Branch names (convention)
| Prefix | Use |
|---|---|
| `feature/...` | something new |
| `fix/...` | fixing a bug |
| `docs/...` | documentation / README only |

The `/` is part of the name, not a folder.

## Conventional commits
`docs: ...` (documentation) · `feat: ...` (new feature) · `fix: ...` (bug fix).
History becomes easy to read.

## Key commands
| Command | What it does |
|---|---|
| `git branch` | list local branches; `*` = the one I'm on |
| `git pull` | get the latest `main` before starting (avoids conflicts later) |
| `git switch -c <name>` | create a new branch and move into it (`-c` = create) |
| `git diff` | show what changed before committing (green `+` added, red `-` removed) |
| `git diff --staged` | same, after `git add` |
| `git push -u origin <name>` | send the branch to GitHub; `-u` links it so next time just `git push` |
| `git branch -d <name>` | delete a local branch (Git refuses if not merged yet, so it's safe) |
| `git push origin --delete <name>` | delete the branch on GitHub |

## Practical: full PR cycle on my hotspot project
Change: add a **Payments** section to the README explaining payment modes.
I chose not to call it "demo": the app already switches with `PAYMENT_PROVIDER` (`mock` for dev/tests, a real gateway later), so the README stays true after I integrate a real gateway.

```bash
cd ~/Desktop/PROJECTS/wifi-hotspot-system
git branch                          # * main
git pull                            # Already up to date.
git switch -c docs/payment-setup    # Switched to a new branch
cat >> README.md <<'END'            # >> appends (a single > would wipe the file!)
...Payments section...
END
git diff                            # @@ -1,3 +1,16 @@ → 13 new green lines
git add README.md && git commit -m "docs: explain payment modes in README"
                                    # [docs/payment-setup 457163b] 1 file changed, 13 insertions(+)
git push -u origin docs/payment-setup
                                    # remote: Create a pull request ... https://github.com/...
```
Then on GitHub: **Compare & pull request** → base `main` ← compare `docs/payment-setup` → **Create pull request** → CI ran → ✅ green → **Merge** → **Confirm merge**.

```bash
git switch main && git pull         # Fast-forward: README.md | 13 +++
git branch -d docs/payment-setup && git push origin --delete docs/payment-setup
```
- **Fast-forward** = Git just moved `main` forward; no conflicts.

## Practical: branch protection on `main`
GitHub → repo → **Settings → Branches → Add classic branch protection rule**
- Branch name pattern: `main`
- ✅ Require a pull request before merging (unticked *Require approvals*: I work alone)
- ✅ Require status checks to pass → selected my CI job `build`
- **Create**

Why: if broken code reaches `main` (e.g. the rate limiter returning 430 instead of 429), the live system can fail. Now CI goes red and GitHub blocks the merge. In a team, this protects everyone.
Note: as repo admin I can still bypass unless *Do not allow bypassing the above settings* is ticked.

## Answer for the friend who cloned my repo
"No STK push" = payments run in `mock` mode; no real gateway is connected yet. That's expected, not a bug.
