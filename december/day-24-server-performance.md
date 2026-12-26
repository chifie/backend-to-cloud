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

## Who is eating the CPU? `top`
```bash
top -bn1 | head -15      # -b batch text, -n1 one snapshot, head = first 15 lines
```
Header: `us` = my programs, `sy` = kernel, `id` = idle, **`wa` = waiting for disk (0 → disk not the problem)**.
`zombie` = finished processes whose parent hasn't cleaned them up (no CPU/RAM, just names).
Columns: `PID`, `%CPU`, `%MEM`, `RES` (real RAM), `S` (R = running, S = sleeping).

What I found: Firefox tabs (`Isolated Web Co`) + `kwin_wayland` (draws the KDE desktop) were the biggest, plus many Docker containers in the background.
Fun fact: `beam.smp` = the **BEAM** VM of Erlang/Elixir (used by RabbitMQ).

Lighter desktop (KDE): turned off animations and blur
```bash
kwriteconfig6 --file kdeglobals --group KDE --key AnimationDurationFactor 0
kwriteconfig6 --file kwinrc --group Plugins --key blurEnabled false
dbus-send --session --dest=org.kde.KWin /KWin org.kde.KWin.reconfigure
```

## Containers: `docker ps` and `docker stats`
```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```
- 17 containers were running since boot (restart policy). `(healthy)` = healthcheck passing.
- `docker stats`: 100% = one core. Biggest: `sokodigital-worker` **~55%**, `supabase_studio` ~43%. Total ≈ 1.4 cores of 4. RAM only ~500 MiB → **CPU was the problem, not RAM**.
- Kept only what I need (hotspot + work), stopped the rest:
```bash
docker ps --format '{{.Names}}' | grep -vE '^(hotspot-db|supabase_.*_eios-platform)$' | xargs -r docker stop
```
`grep -v` keeps the ones that DON'T match · `xargs -r` passes the names to `docker stop` (does nothing if the list is empty).

## Disk: `df -h`
```
/dev/sda3  236G  67G  167G  29%  /  (and /home, Btrfs subvolumes)
/dev/sda2  2.0G  510M 1.3G  28%  /boot
/dev/sda1  599M  21M  579M   4%  /boot/efi
```
- `tmpfs` = lives in RAM, ignore for disk checks.
- Rule for `Use%`: < 70% 🟢 · 80% watch 🟠 · 90%+ act now 🔴 (old logs, `docker system prune`).
- A full disk = database can't write, app crashes.

## Key lesson
Troubleshoot from the big picture to the exact cause:
`uptime` (is there load?) → `top` (which process?) → `docker stats` (which container?) → act.
