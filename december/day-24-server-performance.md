# Day 24: Server Performance (CPU, RAM, Disk, Load)
**Date:** Friday–Saturday, 25–26 Dec 2026 (Week 4 · Servers)
**Status:** Done ✅ (checked my own laptop like a server, found the CPU eaters, stopped them)

## The four vital signs
| Sign | Like… | Command |
|---|---|---|
| **CPU** | the brain thinking | `top`, `nproc` |
| **RAM** | the work table (short-term) | `free -h` |
| **Disk** | the cupboard (long-term) | `df -h` |
| **Load average** | the queue of waiting jobs | `uptime` |

## RAM: `free -h`
```
        total  used  free   shared buff/cache available
Mem:    7.6Gi  4.5Gi 493Mi  771Mi  3.4Gi      3.2Gi
Swap:   7.6Gi  1.8Gi 5.9Gi
```
- **Don't panic at small `free`.** Linux uses spare RAM as **buff/cache** to make files open faster, and gives it back when needed.
- ⭐ **`available` is the real number** (3.2Gi here → fine).
- **Swap** = backup RAM. On Fedora it's **zram** (compressed RAM). Used swap means RAM was tight at some point.
- Danger on a server: `available` near 0 **and** swap keeps growing → slow app, Linux may kill processes (OOM killer).

## Load average: `uptime` + `nproc`
```
22:00:12 up 1:02, 1 user, load average: 5.29, 6.74, 8.00
$ nproc
4
```
- Three numbers = average waiting jobs over the last **1, 5, 15 minutes**.
- Compare with **cores** (`nproc` = 4). Bank with 4 windows: load 4 = full but OK; load 8 = 4 people queuing.
- Rule: load ÷ cores → **< 0.7** safe 🟢 · **≈ 1** full · **> 1 for long** queue 🔴
- Read the **trend**: 8.00 → 6.74 → 5.29 = getting better.
