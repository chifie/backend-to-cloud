# Week 2 Review — Docker and Spring Boot
**Dates:** 7–13 Dec 2026
**Includes:** Day 12 (Sun 13 Dec) headless server + static IP lab

## Recap
| Day | Date | Topic | Key lesson | My rating (1-3) |
|---|---|---|---|---|
| 6 | 7 Dec | Docker basics | Image = recipe, container = running copy | |
| 7 | 8 Dec | Dockerfile | Layers: least changing first | |
| 8 | 9 Dec | Spring Boot intro | Embedded Tomcat -> one jar runs anywhere | |
| 9 | 10 Dec | DI + REST controller | Constructor injection; controller -> service | |
| 10 | 11 Dec | Maintenance + hardening | journalctl, df/du, ufw allow 22 before enable | |
| 11 | 12 Dec | Project: Spring Boot in Docker | Multi-stage: JDK builds, JRE runs | |
| 12 | 13 Dec | Headless + static IP | netplan try before apply | |

## Day 12 — Headless server + static IP
- Headless = no monitor/desktop, managed only over SSH.
- `systemctl get-default` -> `multi-user.target` (headless) vs `graphical.target` (desktop).
- Static IP needs 4 values: address (/24), gateway, DNS, interface name.
- Commands: `ip a`, `ip route`, `cat /etc/resolv.conf`, `ls /etc/netplan/`.
- Netplan YAML: spaces only, no tabs. `netplan try` (auto-rollback after 120 s) before `netplan apply`.
- Pick a static IP outside the router's DHCP range.
- Pre-flight before unplugging the monitor: static IP works, ping gateway + DNS, SSH enabled, key login tested in a second window, ufw allows 22.

## Self-test
- [ ] Container vs VM
- [ ] Write a 2-stage Dockerfile from memory
- [ ] What @SpringBootApplication combines
- [ ] Why money is BigDecimal
- [ ] Disk at 100%: first 3 commands
- [ ] One image, different config per environment
- [ ] Why a server needs a static IP

## What went wrong this week (and fixes)
- javac not found -> Fedora had only the JRE; installed java-25-openjdk-devel.
- nano opened 4 files -> filename had spaces; always use dashes in filenames.

## Weak spots to repeat next Sunday
-

## Next week (Week 3)
Docker Compose, volumes and networks, Spring Data JPA + PostgreSQL, Flyway, server troubleshooting.

## Revision practicals
- 28 Dec 2026: Docker basics lab ✅ (run, ps, ports, logs, exec, stop/rm, images)
- 29 Dec 2026: multi-stage Dockerfile for the hotspot backend ✅ (built, ran on deploy_default, merged as PR #3)
- **Week 2 revision complete ✅**
