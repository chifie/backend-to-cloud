# Day 15 — Spring Data JPA + PostgreSQL
**Date:** Wednesday, 16 Dec 2026 (Week 3 · Compose and JPA)
**Status:** Theory done · Lab: Hotspot API project

## Words
| Word | Meaning |
|---|---|
| JPA | Standard rules for mapping Java classes to tables (ORM) |
| Hibernate | Library that follows JPA and writes the SQL |
| Entity | Java class = table, one object = one row |
| Repository | Interface with save/find/delete; Spring writes the code |
| DataSource | DB connection (url, username, password) |

## Entity annotations
| Annotation | Purpose |
|---|---|
| `@Entity` | This class is a table |
| `@Table(name = "packages")` | Table name |
| `@Id` + `@GeneratedValue(strategy = IDENTITY)` | Primary key, auto-increment |
| `@Column(nullable = false, unique = true, length = 50)` | Column rules |
| `@Column(precision = 10, scale = 2)` | Money: numeric(10,2) + BigDecimal |

- An entity needs a no-arg constructor (protected is fine).
- Don't name a class `Package` (clashes with java.lang.Package).

## Repositories + derived queries
```java
public interface PackageRepository extends JpaRepository<WifiPackage, Long> {
    List<WifiPackage> findByActiveTrueOrderByPriceTzsAsc();
    boolean existsByNameIgnoreCase(String name);
}
```
- JpaRepository gives: save, findById, findAll, deleteById, count.
- Spring reads the method name and builds the SQL.

## Connecting to PostgreSQL
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/hotspot
spring.datasource.username=hotspot
spring.datasource.password=${DB_PASSWORD}
spring.jpa.open-in-view=false
```

## ddl-auto
| Value | Does | Use |
|---|---|---|
| update | Changes tables to match entities | Learning only |
| validate | Only checks tables match | With Flyway |
| create-drop | Create on start, drop on stop | Tests |
| none | Nothing | Production |

## Transactions + layers
- `@Transactional` on service methods: all-or-nothing; `readOnly = true` for reads.
- controller (HTTP) -> service (rules) -> repository (DB).
- DTO records in and out; never expose the entity directly.
