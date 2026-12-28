# E-Commerce Microservices — Centralized Configuration Repository

**Author:** Hyndi Mehdi  
**Main Microservices Repository:** [microservices-architecture-impl](https://github.com/mehdi99-jpg/microservices-architecture-impl)

---

## Overview

This repository is the **dedicated external Git configuration repository** used by **Spring Cloud Config Server (`config-service`)** in the `ecom-ms-app` microservices architecture.

Separating configuration from application source code follows microservices best practices:
- **Centralized management:** All microservice properties are stored and versioned in one place.
- **Environment isolation:** Supports `default`, `dev`, and `prod` Spring profiles without rebuilding services.
- **Dynamic updates:** Running services can reload updated properties at runtime via `POST /actuator/refresh` without restarts.
- **Independent lifecycle & access control:** Configuration changes are tracked, audited, and rolled back independently from application code releases.

---

## Configuration Files Structure

| File | Scope | Description |
| :--- | :--- | :--- |
| `application.properties` | **Global (all services)** | Shared default parameters inherited by every microservice (`global.params.*`). |
| `customer-service.properties` | `customer-service` (`default`) | H2 database (`customers-db`), JPA/SQL, Eureka discovery, **MCP Streamable HTTP Server (`spring.ai.mcp.server.protocol=streamable`)**, Actuator, colored logging, and default `customer.params`. |
| `customer-service-dev.properties` | `customer-service` (`dev`) | Development profile overrides (`customer.params.x=88`, `customer.params.y=99`). |
| `customer-service-prod.properties` | `customer-service` (`prod`) | Production profile overrides (`customer.params.x=33`, `customer.params.y=44`). |
| `inventory-service.properties` | `inventory-service` (`default`) | H2 database (`products-db`), JPA/SQL, Eureka discovery, **MCP Streamable HTTP Server (`streamable`)**, Actuator, and colored logging. |
| `inventory-service-dev.properties` | `inventory-service` (`dev`) | Development overrides (`DEBUG` logging, H2 console & SQL logging enabled). |
| `inventory-service-prod.properties` | `inventory-service` (`prod`) | Production overrides (`INFO` logging, H2 console & SQL disabled, restricted Actuator endpoints). |
| `billing-service.properties` | `billing-service` (`default`) | H2 database (`billing-db`), Eureka discovery, **MCP Streamable HTTP Server (`streamable`)**, Actuator health details, Resilience4J (CircuitBreaker, Retry, RateLimiter, Bulkhead, TimeLimiter), OpenFeign timeouts, and colored logging. |
| `billing-service-dev.properties` | `billing-service` (`dev`) | Development overrides (`DEBUG` logging, smaller Resilience4J thresholds for local testing). |
| `billing-service-prod.properties` | `billing-service` (`prod`) | Production overrides (`INFO` logging, H2 console disabled, restricted health details, production Resilience4J limits). |
| `ecom-bot.properties` | `ecom-bot` (`default`) | Local Ollama (`http://localhost:11434`, `qwen2.5:7b`), MCP Client Streamable HTTP connections (`8081`, `8082`, `8083`), safe bot token placeholders (`${ECOM_DISCORD_BOT_TOKEN:}`, `ecom.telegram.token=${ECOM_TELEGRAM_BOT_TOKEN:}`), Discord `MESSAGE_CONTENT` intent, Eureka discovery, Actuator, and colored logging. |
| `ecom-bot-dev.properties` | `ecom-bot` (`dev`) | Development overrides (`temperature=0.7`, `DEBUG` logging for `net.mhyndi.ecombot`). |
| `ecom-bot-prod.properties` | `ecom-bot` (`prod`) | Production overrides (deterministic `temperature=0.2`, `INFO` logging, restricted Actuator endpoints). |

> **Security Note (Secrets Hygiene):** Discord and Telegram bot tokens are **never** hardcoded in this repository. Only placeholder references (`${ECOM_DISCORD_BOT_TOKEN:}` and `${ECOM_TELEGRAM_BOT_TOKEN:}`) are stored here; real tokens are injected at runtime from a local gitignored `ecom-bot/.env` file or OS environment variables.

---

## How Config Server Uses This Repository

`config-service` (running on port `9999`) connects directly to this repository:

```properties
spring.cloud.config.server.git.uri=https://github.com/mehdi99-jpg/ecom-ms-config-repo.git
spring.cloud.config.server.git.default-label=main
```

Each microservice fetches its configuration at startup via:

```properties
spring.config.import=optional:configserver:http://localhost:9999
```

### Example Config Server Endpoints

- Global config: `GET http://localhost:9999/application/default`
- Customer Service: `GET http://localhost:9999/customer-service/{default|dev|prod}`
- Inventory Service: `GET http://localhost:9999/inventory-service/{default|dev|prod}`
- Billing Service: `GET http://localhost:9999/billing-service/{default|dev|prod}`
- AI Agent (`ecom-bot`): `GET http://localhost:9999/ecom-bot/{default|dev|prod}`

### Live Configuration Refresh

After committing and pushing a change to this repository, refresh any running microservice without restarting it:

```http
POST http://localhost:<service-port>/actuator/refresh
```

> **Production Remark — Automating Config Updates:**  
> Instead of manually calling `/actuator/refresh` on every microservice instance, this setup can be automated in production via:
> - **Spring Cloud Bus (`RabbitMQ` / `Kafka`):** A single `POST /actuator/busrefresh` refreshes all microservices simultaneously.
> - **GitHub Webhook + Spring Cloud Config Monitor + Spring Cloud Bus:** Pushing a commit to this repository automatically notifies `config-service` (`POST /monitor`), which detects the changed `.properties` files and broadcasts targeted refresh events over the Bus to only the affected services.
> - **Scheduled `ContextRefresher` Polling:** Periodic client-side refresh (`@Scheduled`) when running without a message broker.
