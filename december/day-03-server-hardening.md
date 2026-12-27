# Day 3 — Server Hardening
**Date:** Friday, 4 Dec 2026 (Week 1 · Servers)
**Status:** Theory done · Lab done ✅ (23 Dec 2026, revision on Killercoda)

## Why harden a server?
As soon as a server has a public IP, bots start trying to log in, usually within minutes.
Hardening = closing every door I don't need, so only I and my app's traffic get in.

## The 5 core steps
1. **No root login over SSH.** Attackers always try `root` first. Use a normal user + `sudo`.
2. **SSH keys only, passwords off.** In `/etc/ssh/sshd_config`:
   - `PermitRootLogin no`
   - `PasswordAuthentication no`
   - Golden rule: test key login in a *second* terminal before closing the first one.
3. **Firewall (ufw): open only what's needed.**
   - 22 = SSH · 80 = HTTP · 443 = HTTPS
   - Everything else blocked. The app on port 8000 stays private; Nginx forwards to it.
   - Allow SSH **before** enabling ufw, or I lock myself out.
4. **fail2ban.** Watches login logs and bans IPs that keep failing.
5. **Automatic security updates.** `unattended-upgrades` installs security patches automatically.

## Key commands
| Command | What it does |
| --- | --- |
| `sudo ufw allow OpenSSH` | Allow SSH through the firewall |
| `sudo ufw allow 'Nginx Full'` | Allow ports 80 and 443 |
| `sudo ufw enable` / `sudo ufw status` | Turn on the firewall / see the rules |
| `sudo systemctl restart ssh` | Apply SSH config changes |
| `sudo fail2ban-client status sshd` | See banned IPs |
| `sudo apt install unattended-upgrades` | Turn on automatic security updates |

## Check yourself
- Why disable root login if root has a strong password? → `root` is the first username every attacker tries.
- Why allow port 22 before `ufw enable`? → Otherwise the firewall cuts my own SSH connection.
- Should I open port 8000 in ufw? → No. Nginx on 80/443 forwards to it; the app stays private.

## Lab done: 23 Dec 2026 (revision practical, Killercoda Ubuntu)
**SSH hardening**
- Created user `hotspot`, added my public key to `~/.ssh/authorized_keys` (`chmod 700 ~/.ssh`, `600 authorized_keys`).
- `ssh hotspot@localhost` still asked for a password → the account was locked by `--disabled-password`; fixed with `usermod -p '*' hotspot`.
- `PermitRootLogin no` / `PasswordAuthentication no` didn't apply at first:
  - `/etc/ssh/sshd_config` had no `Include` line → added `Include /etc/ssh/sshd_config.d/*.conf` at the top.
  - `50-cloud-init.conf` said `PasswordAuthentication yes` and is read before `hardening.conf` (alphabetical order, **first value wins**) → renamed mine to `00-hardening.conf`.
  - Verified with `sshd -t` (syntax) and `sshd -T | grep -E 'permitrootlogin|passwordauthentication'` → both `no` ✅
- 700 = rwx for owner only · 600 = rw for owner only (read 4, write 2, execute 1).

**ufw**
```bash
ufw allow 22 && ufw allow 80 && ufw allow 443 && ufw --force enable && ufw status verbose
```
Active · deny incoming · allow outgoing · deny routed · 22/80/443 ALLOW IN (v4 + v6) ✅

**fail2ban**
```bash
apt update && apt install -y fail2ban
printf '[sshd]\nenabled = true\nbackend = systemd\nmaxretry = 3\nbantime = 10m\n' > /etc/fail2ban/jail.local
systemctl restart fail2ban && systemctl status fail2ban --no-pager
```
`jail.local` survives updates. The socket error right after restart was timing (server not ready yet); status showed `active (running)` + `Server ready` ✅
