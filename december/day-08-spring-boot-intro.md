# Day 8 — Spring Boot Introduction
**Date:** Wednesday, 9 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab pending

## What Spring Boot is
- **Spring** = a big Java framework (dependency injection, web, data, security).
- **Spring Boot** = Spring with sensible defaults, so I write business code instead of configuration.
- It has an **embedded web server (Tomcat)** → the app runs as one `.jar` with `java -jar app.jar`. No separate server install.

## Spring Initializr (start.spring.io)
Generates a ready project. Choices:
- Project: **Maven** · Language: **Java** · Java: **21**
- Group: `tz.pamojapesa` · Artifact: `payments`
- Dependencies: **Spring Web**, **Spring Data JPA**, **PostgreSQL Driver**, **Validation**

## Maven
- Build tool + dependency manager (like npm for Java). Config file: `pom.xml`.
- **Starters** bundle dependencies: `spring-boot-starter-web` = Spring MVC + Tomcat + JSON.
- Commands:
  ```bash
  ./mvnw spring-boot:run      # run the app (uses the Maven wrapper, no install needed)
  ./mvnw test                 # run tests
  ./mvnw package              # build target/payments-0.0.1-SNAPSHOT.jar
  java -jar target/*.jar      # run the built jar
  ```

## Project structure
```text
payments/
├── pom.xml                         # dependencies + build config
├── mvnw                            # Maven wrapper
└── src/
    ├── main/
    │   ├── java/tz/pamojapesa/payments/
    │   │   └── PaymentsApplication.java   # main class, @SpringBootApplication
    │   └── resources/
    │       └── application.properties     # config: port, DB URL, etc.
    └── test/java/...                      # tests
```

## Auto-configuration
- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`.
- Boot looks at what's on the classpath and configures it for me:
  - `spring-boot-starter-web` present → starts Tomcat on port 8080
  - PostgreSQL driver + JPA present → creates a DataSource from `application.properties`
- I override defaults in `application.properties`:
  ```properties
  server.port=8081
  spring.datasource.url=jdbc:postgresql://localhost:5432/payments
  spring.datasource.username=payments_app
  spring.datasource.password=${DB_PASSWORD}
  ```

## Connection to work
Pamoja Pesa backend services are Spring Boot. The same server lessons apply:
Spring Boot (embedded Tomcat) = application server, Nginx in front, systemd or Docker keeps it alive.

