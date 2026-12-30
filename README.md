# Keep Dishes Going — Backend

A Spring Boot backend for restaurant menu management and customer ordering.

## Overview

Restaurant owners can manage restaurants and dishes, including publishing menu changes and updating availability. Customers can browse restaurants and place orders. The backend also contains identity, pricing and payment modules.

## Technology stack

- Java 21 and Spring Boot 3.3.5
- Gradle with Kotlin build scripts
- Spring Data JPA and PostgreSQL
- Spring Security OAuth2 Resource Server and Keycloak
- Spring AMQP and RabbitMQ
- Stripe Java SDK
- Docker Compose for local infrastructure

## Key features

- Restaurant and dish management for owners
- Menu publication and dish stock status
- Restaurant opening status management
- Order creation and retrieval
- Stripe webhook handling

## Architecture

The backend is organized into functional modules under `backend-code/src/main/java/be/kdg/prog6/project/`. Domain classes and adapters are grouped within modules. The main areas are identity management, restaurant management, order management, pricing and payments. Shared code lives in `common/`.

## Local setup

### Prerequisites

- JDK 21
- Gradle compatible with the project's build scripts
- Docker with Docker Compose

The repository includes Gradle wrapper support files but no wrapper launch scripts were found at the project root or in `backend-code/`. The commands below use an installed Gradle distribution.

### Infrastructure

The Compose file is in `backend-code/infrastructure/`. Review its service settings and provide the environment values required for your local setup. Start the supporting services from the repository root:

```bash
docker compose -f backend-code/infrastructure/docker-compose.yaml up -d app_postgres app_rabbitmq idp_mysql idp_keycloak
```

Configure the Keycloak realm and users expected by the application. Review `backend-code/src/main/resources/application.properties` and `application.yml` for local connection and identity settings. Supply payment credentials through your local environment when testing Stripe integration. Keep credentials out of version control.

## Run

From the repository root, build and start the backend with

```bash
gradle -p backend-code build
gradle -p backend-code bootRun
```

## Testing

```bash
gradle -p backend-code test
```

Some functionality depends on the configured database, identity provider and external payment integration.

## API examples

| Resource | Base path |
| --- | --- |
| Owner restaurant management | `/owner/restaurant` |
| Orders | `/api/orders` |
| Stripe webhooks | `/api/webhooks/stripe` |

## Project structure

```text
backend-code/
  build.gradle.kts       Gradle build configuration
  infrastructure/        Docker Compose services
  src/main/java/         Application and domain modules
  src/main/resources/    Application configuration
  src/test/              Tests
```
