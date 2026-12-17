# Day 16 — Flyway Migrations + Validation
**Date:** Thursday, 17 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Lab: Hotspot API project

## Flyway
- Version control for the database: numbered SQL files, run in order.
- Folder: `src/main/resources/db/migration/`
- Naming: `V1__create_packages.sql` (capital V, number, TWO underscores, description).
- Records every run in `flyway_schema_history` (with a checksum).
- Golden rule: never edit a migration that already ran -> "checksum mismatch", app won't start. Add a new `V4__...sql` instead.
- With Flyway: `spring.jpa.hibernate.ddl-auto=validate`.
- Seed data (default rows) can go in a migration with INSERT.

| | ddl-auto=update | Flyway |
|---|---|---|
| Who changes tables | Hibernate (guessing) | Me, in SQL files |
| History | None | Versioned in git |
| Same on every server | Not guaranteed | Yes |
| Production-safe | No | Yes |

## Example migration
```sql
CREATE TABLE packages (
    id             BIGSERIAL PRIMARY KEY,
    name           VARCHAR(50)    NOT NULL UNIQUE,
    duration_hours INTEGER        NOT NULL CHECK (duration_hours BETWEEN 1 AND 720),
    price_tzs      NUMERIC(10, 2) NOT NULL CHECK (price_tzs > 0),
    active         BOOLEAN        NOT NULL DEFAULT TRUE
);
```

## Validation
| Annotation | Rule |
|---|---|
| `@NotBlank` | Not null, not empty, not only spaces |
| `@NotNull` | Must be present |
| `@Size(max = 50)` | Length limit |
| `@Min` / `@Max` | Number range |
| `@Positive` | Greater than 0 |
| `@Digits(integer = 8, fraction = 2)` | Money shape |
| `@Pattern(regexp = "...")` | Must match a regex |
| `@Email` | Valid email |

```java
public record CreatePackageRequest(
        @NotBlank @Size(max = 50) String name,
        @NotNull @Min(1) @Max(720) Integer durationHours,
        @NotNull @Positive @Digits(integer = 8, fraction = 2) BigDecimal priceTzs) {}

@PostMapping
public PackageResponse create(@Valid @RequestBody CreatePackageRequest request) { ... }
```
- `@Valid` switches the rules on -> invalid input = 400 Bad Request, never reaches the service.
- Two layers: validation (clear 400) + DB constraints NOT NULL / UNIQUE / CHECK (last safety net).
