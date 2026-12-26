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
