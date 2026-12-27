# Day 4 — Java Refresh, PostgreSQL Server, HTTPS
**Date:** Saturday, 5 Dec 2026 (Week 1 · Servers)
**Status:** Java revised · PostgreSQL lab done · HTTPS theory done (lab needs VPS + domain)

## 1. Java refresh
- **OOP:** private fields (encapsulation), interfaces as contracts (e.g. `PaymentProvider` → `MpesaProvider`), prefer composition over inheritance.
- **Money = `BigDecimal`, never `double`** (`0.1 + 0.2` ≠ `0.3` with double).
- **Collections:**
  | Type | Use | Example |
  | --- | --- | --- |
  | `List` | Ordered, duplicates OK | Transactions |
  | `Set` | No duplicates | Processed callback IDs (idempotency) |
  | `Map` | Lookup by key | phone → balance |
- **Streams:** `filter` → `map` → `sum`/`collect`. Example: total of SUCCESS transactions.
- **`record`:** short immutable data class → used as DTOs in Spring Boot.
- **Exceptions:** Spring Boot mostly uses unchecked (`RuntimeException`). Custom ones for business rules (`InsufficientFundsException`). Never use an empty `catch {}`.

## 2. PostgreSQL as a server
- Runs as a **systemd service**, listens on port **5432** (our UAT used 5433).
- **Never** let apps connect as `postgres` superuser → one role per app (least privilege).
- `postgresql.conf` → `listen_addresses` = which interfaces it listens on.
- `pg_hba.conf` → the guest list: which user, which DB, from which IP, which auth method.
- Money column = `NUMERIC(12,2)`, never `float`.

### Commands
```bash
apt-get install -y postgresql
systemctl status postgresql
ss -tulpn | grep 5432
sudo -u postgres psql -c "CREATE USER payments_app WITH PASSWORD '...';"
sudo -u postgres psql -c "CREATE DATABASE payments OWNER payments_app;"
psql -h 127.0.0.1 -U payments_app -d payments
pg_dump -h 127.0.0.1 -U payments_app payments > payments_backup.sql   # backup
psql -h 127.0.0.1 -U payments_app -d payments < payments_backup.sql   # restore
```

### Break-it result
- `systemctl stop postgresql` → `psql` gives **Connection refused**.
- Same as the UAT deploy error `connection refused 127.0.0.1:5433`: nothing listening on that port.
- First checks: is the service/container running? What do its logs say?
- **A backup you've never restored is not a backup.**

## 3. HTTPS + Let's Encrypt
- HTTP = plain text. HTTPS = HTTP + **TLS** encryption. Mandatory in fintech.
- A **certificate** proves the server's identity, signed by a trusted **CA**.
- **Let's Encrypt** = free, automated CA. **certbot** gets the cert, configures Nginx and auto-renews.
- **HTTP-01 challenge:** Let's Encrypt fetches a secret file from my domain on port 80 → proves I own it.
- Needs: VPS with public IP + domain + DNS A record + ports 80/443 open.
- **TLS termination at Nginx:** Nginx handles HTTPS; the app still runs plain HTTP on 127.0.0.1.

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d api.mydomain.com
sudo certbot renew --dry-run
```

## Lessons
- `connection refused` = nothing is listening on that port → check the service first.
- Test restores, not just backups.

## Revision practical: 27 Dec 2026 (Killercoda) ✅
```bash
apt install -y postgresql
sudo -u postgres psql -c "CREATE USER hotspot WITH PASSWORD '<dev-password>';" -c "CREATE DATABASE hotspot OWNER hotspot;"
ss -tlnp | grep 5432
```
- PostgreSQL 16, cluster `16/main`. `CREATE ROLE` + `CREATE DATABASE` ✅
- `--auth-local peer` → inside the server, Linux username = DB user (no password for `sudo -u postgres`).
- `--auth-host scram-sha-256` → network connections (like Spring Boot) need a password, stored securely.
- `LISTEN 127.0.0.1:5432` → database only reachable inside the server, never exposed ✅
- HTTPS lab still waits for a VPS + domain.
