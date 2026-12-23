# Day 22: JUnit 5 Testing (+ Week 1 hardening practical)
**Date:** Wednesday, 23 Dec 2026 (Week 4 · Testing)
**Status:** Done ✅ (first tests run on my own project, broken on purpose, then fixed)

## Part 1: Week 1 practical (Killercoda): ufw + fail2ban

### ufw (Uncomplicated Firewall)
```bash
ufw allow 22 && ufw allow 80 && ufw allow 443   # SSH, HTTP, HTTPS
ufw --force enable                              # turn the firewall on
ufw status verbose                              # check
```
- Default: deny incoming, allow outgoing, deny routed (the server is not a router).
- Only 3 doors open: 22, 80, 443 (IPv4 + IPv6).

### fail2ban (second guard: bans anyone who keeps guessing passwords)
```bash
apt update && apt install -y fail2ban
printf '[sshd]\nenabled = true\nbackend = systemd\nmaxretry = 3\nbantime = 10m\n' > /etc/fail2ban/jail.local
systemctl restart fail2ban
systemctl status fail2ban --no-pager
fail2ban-client status sshd
```
- `jail.local`, not `jail.conf`: updates can overwrite the main file, but never `.local` (same idea as `00-hardening.conf`).
- `maxretry = 3` → 3 wrong tries; `bantime = 10m` → banned for 10 minutes.
- **Lesson:** `Failed to access socket path ... Is fail2ban running?` came because the client asked *the same second* as the restart, before the server was ready. `systemctl status` showed `active (running)` + `Server ready`. Always check status before guessing.
- **WARNING ≠ ERROR.** The `SyntaxWarning`s during install and `allowipv6 not defined` were warnings only.

## Part 2: JUnit 5

### What a test is
Small code that checks my main code gives the right answer. CI runs them; if one fails, CI turns red and bad code doesn't reach production.
- Java → JUnit 5 · Python → pytest · Node → Jest / Vitest · Flutter → `test`

### Arrange, Act, Assert
1. **Arrange**: prepare (create the object)
2. **Act**: call the method being tested
3. **Assert**: check the answer (`assertEquals(expected, actual)`)

```java
@Test
void package500GivesSixHours() {
    WifiPackage p = new WifiPackage("6h", 500, 6);   // Arrange
    int hours = p.getHours();                         // Act
    assertEquals(6, hours);                           // Assert
}
```

### Unit vs integration tests
| Unit test | Integration test |
|---|---|
| One small piece alone | Many pieces together (controller + service + DB) |
| No database, very fast | `@SpringBootTest`, slower, needs Postgres |
| e.g. `RateLimiterTests` | e.g. `PurchaseControllerTests`, `SessionFlowTests` |

### Where tests live and how to run them
- Main code: `src/main/java` · Tests: `src/test/java` · Name: `Thing` → `ThingTests`
- `./mvnw test` → all tests · `./mvnw test -Dtest=RateLimiterTests` → one class only
- Surefire = the Maven part that runs tests. Reports: `target/surefire-reports/`

## Part 3: Practical on wifi-hotspot-system
```bash
cd ~/Desktop/PROJECTS/wifi-hotspot-system/backend
find src/test -name "*.java"     # list test files (just lists, doesn't run)
cat src/test/java/com/chifie/hotspot/config/RateLimiterTests.java   # read it
./mvnw test -Dtest=RateLimiterTests                                 # run it
```
- My project already has 8 test classes + `ApiTestSupport` (helper).
- It uses **AssertJ**: `assertThat(x).isEqualTo(429)` (same idea as `assertEquals`).

### What RateLimiterTests checks
1. **blocksOnlyTheKeyThatWentOverTheLimit**: user "a" gets 2 requests/minute; the 3rd is refused with **429 Too Many Requests**; user "b" is still allowed.
2. **allowsAgainWhenThePeriodIsOver**: after the time window passes, "a" is allowed again (no assert; passes if no exception).
3. **productionRefusesDevelopmentSettings**: in production, `mock` payments and `dev_gateway_key` are refused.

### Result: `Tests run: 3, Failures: 0` → **BUILD SUCCESS** 🟢

### Broke it on purpose 🔴
```bash
sed -i 's/isEqualTo(429)/isEqualTo(430)/' src/test/java/com/chifie/hotspot/config/RateLimiterTests.java
./mvnw test -Dtest=RateLimiterTests
```
Output: `Failures: 1`, `expected: 430 but was: 429`, `RateLimiterTests.java:24`, **BUILD FAILURE**.
The test tells you exactly which test, what it expected, what it got, and the line number.

### Fixed it 🟢
```bash
sed -i 's/isEqualTo(430)/isEqualTo(429)/' src/test/java/com/chifie/hotspot/config/RateLimiterTests.java
./mvnw test -Dtest=RateLimiterTests
```
- `Recompiling the module because of changed source code`: Maven only recompiles what changed.
- **Failure** = assert got the wrong answer · **Error** = the test crashed unexpectedly.
- Harmless warnings: `HTTP Status: 401` (private Maven repos, not needed) and `sun.misc.Unsafe ... lombok` (old Lombok method; update Lombok later).

## Key points
- Tests + CI = a guard that stops broken code reaching production.
- Arrange, Act, Assert (not "accept").
- Warning ≠ Error. When something fails: check status, read the message, don't guess.

## Next
- 24 Dec: Week 1 practical part 2 (Nginx + systemd + PostgreSQL for hotspot), then Day 23 at night.
- Practical plan: two days per past week.
