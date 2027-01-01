# Day 31: Database backups with cron, then a restore test
**Date:** Friday, 1 Jan 2027 (Week 5 · CD)
**Status:** Done ✅ (laptop, hotspot Postgres in Compose). Same script moves to the VPS later.

## Why
The hotspot database holds packages, customers, devices and payments. A dead disk, a wrong `DELETE` or a bad migration, and without a backup it's gone.

Three parts:
1. **Dump**: `pg_dump` copies the whole database into one file.
2. **Schedule**: `cron` runs it by itself every night.
3. **Restore test**: put the backup into a fresh database and check the data is really there.

> A backup you have never restored is not a backup, it's a hope.

## 1. Know what's in the database first
```
docker exec hotspot-db psql -U hotspot -d hotspot -c "\dt"
```
9 tables: admin_users, customers, devices, flyway_schema_history, gateway_commands, packages, payments, session_events, sessions.

`pg_stat_user_tables.n_live_tup` showed **0** everywhere. It is only a statistics **estimate** and can reset on restart. For checks, use exact counts:
```
SELECT (SELECT count(*) FROM flyway_schema_history) AS flyway,
       (SELECT count(*) FROM packages) AS packages, ...
```
Result: flyway 4 · packages 2 · customers 2 · admins 1.

**Marker row** so the restore test proves the backup is from *now*:
```
INSERT INTO packages (name, duration_minutes, price_tzs) VALUES ('Backup Test 2027', 30, 100);
```
It got `id` 96, not 3: identity sequences only move forward; failed or rolled-back inserts (e.g. tests) use numbers too. Gaps are normal → never count rows by `id`.

## 2. Dump
```
mkdir -p ~/backups/hotspot
docker exec hotspot-db pg_dump -U hotspot -d hotspot -Fc > ~/backups/hotspot/hotspot-$(date +%F_%H%M).dump
```
| Part | Why |
|---|---|
| `~/backups/` | Outside the Git project: data never goes to GitHub |
| `docker exec` (no `-t`) | `-t` would alter bytes and corrupt a binary file |
| `-Fc` | Custom format: compressed, restored with `pg_restore`, can pick single tables |
| `>` | The dump is written on the laptop, not inside the container |
| `$(date +%F_%H%M)` | Unique name per run, e.g. `hotspot-2027-01-01_2000.dump` |

Result: 27 KB.

## 3. Restore test (into a NEW database, never over the real one)
```
docker exec hotspot-db createdb -U hotspot hotspot_restore
docker exec -i hotspot-db pg_restore -U hotspot -d hotspot_restore --no-owner < "$(ls -t ~/backups/hotspot/*.dump | head -1)"
```
- `-i` + `<` feeds the laptop file into the container (opposite of the dump's `>`).
- `--no-owner` so it also restores on a server with a different DB user.
- `ls -t ... | head -1` = newest backup.

| | Before | After restore |
|---|---|---|
| flyway | 4 | 4 ✅ |
| packages | 3 | 3 ✅ |
| customers | 2 | 2 ✅ |
| admins | 1 | 1 ✅ |
| marker | 96 · Backup Test 2027 · 100 | same ✅ |

## 4. The script: `~/backups/hotspot-backup.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail
DIR="$HOME/backups/hotspot"
FILE="$DIR/hotspot-$(date +%F_%H%M).dump"
mkdir -p "$DIR"
/usr/bin/docker exec hotspot-db pg_dump -U hotspot -d hotspot -Fc > "$FILE.tmp"
mv "$FILE.tmp" "$FILE"
find "$DIR" -name 'hotspot-*.dump' -mtime +7 -delete
echo "$(date '+%F %T') OK $FILE $(du -h "$FILE" | cut -f1)"
```
| Line | Why |
|---|---|
| `set -euo pipefail` | Stop at the first error; never leave an empty file that looks like a backup |
| `/usr/bin/docker` | cron has a tiny `PATH`; full path avoids "docker: not found" |
| `.tmp` then `mv` | A half-finished dump never gets the real name |
| `find -mtime +7 -delete` | Retention: keep 7 days, disk never fills |
| `echo ... OK` | One log line per run |

Tested by hand first: `OK .../hotspot-2027-01-01_2004.dump 28K`.

## 5. cron
Fedora: package `cronie`, service `crond`. Checked: installed, `active`, `enabled` (starts on boot).

```
30 22 * * * /home/chifie/backups/hotspot-backup.sh >> /home/chifie/backups/backup.log 2>&1
```
| Field | Meaning | Here |
|---|---|---|
| 1 | minute | 30 |
| 2 | hour (0–23) | 22 |
| 3 | day of month | `*` every |
| 4 | month | `*` every |
| 5 | day of week | `*` every |

→ every night at 22:30 (after study time; the laptop is usually off at 2 am, a real server would use a quiet hour like 02:00).

- `>> log 2>&1`: cron has no screen, the log is how you see what happened.
- Tested with a temporary `* * * * * ... #TEST` line (every minute): log showed `20:06:02 OK` and `20:07:01 OK` → cron ran it by itself.
- Removed the test line: `crontab -l | grep -v '#TEST' | crontab -` (crontab keeps a backup at `~/.cache/crontab/crontab.bak`).

## Cleanup
`dropdb hotspot_restore`, marker row deleted (`DELETE 1`). Backups kept; the script's retention removes them after 7 days.

## Later, on the VPS (Oracle)
Same script + same cron line. Plus: copy backups **off the server** (a backup on the same disk dies with the disk).

## Self-test
- [ ] Why restore into a new database, not the real one?
- [ ] Why is `n_live_tup` wrong for checking a backup?
- [ ] What does `set -euo pipefail` protect against?
- [ ] Why `/usr/bin/docker` inside a cron script?
- [ ] Read `30 22 * * *` aloud. What is `0 2 * * 1`?
- [ ] Why is a backup on the same disk not enough?
