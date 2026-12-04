# jACApp infrastructure

The **master compose** of the jACApp system. This repository contains infrastructure
only — no application code, no Dockerfiles. Every service is a separate repository
that keeps its own `Dockerfile`, and this compose builds and wires them together.

## Repository layout (clone the services next to this folder)

```
jACApp/
├── infra/              ← this repository
├── apiGateway/         Spring Cloud Gateway (single entry point, port 8080)
├── authService/        Keycloak with custom SPI providers + realm import
├── userService/        profiles, payment cards, Redis cache, PostgreSQL
├── orderService/       orders and order items, PostgreSQL, Kafka
└── paymentService/     payments, MongoDB, Kafka
```

Build contexts in `docker-compose.yaml` are sibling paths (`../apiGateway`,
`../authService`, ...), so all five repositories must be cloned next to each other.

## Services

| Compose service | Built from | Publishes |
|---|---|---|
| `keycloak-db` | `postgres:15-alpine` | — |
| `keycloak` | `../authService` | — |
| `user-db` | `postgres:15-alpine` | — |
| `redis` | `redis:7-alpine` | — |
| `user-app` | `../userService` | — |
| `order-db` | `postgres:15-alpine` | — |
| `order-app` | `../orderService` | — |
| `kafka` | `apache/kafka:4.0.0` (KRaft) | — |
| `payment-db` | `mongo:7` | — |
| `payment-app` | `../paymentService` | — |
| `api-gateway` | `../apiGateway` | **8080** |

Only the gateway publishes a port: clients talk to `http://localhost:8080`, everything
else stays on the internal `jacapp-network`.

## Run

```bash
cp .env.example .env      # Windows: Copy-Item .env.example .env
# fill in the values: each password, JC_CLIENT_SECRET (the same as in authService),
# INTERNAL_API_KEY (any long random string, shared by the internal endpoints)

docker compose up --build -d
```

Healthchecks and `depends_on: condition: service_healthy` make the gateway start last,
after Keycloak and all services it routes to.

First start imports the Keycloak realm. To re-import the realm after changing
`../authService/realm/jacapp-realm.json`:

```bash
docker compose down -v && docker compose up --build -d
```

> Note: `down -v` removes the database volumes, so the stack starts with empty
> databases; Liquibase recreates the schemas on the next start.

## Debugging from the host

The committed compose is deliberately closed. To reach Keycloak, Kafka or MongoDB
from the host, copy `docker-compose.override.example.yaml` to
`docker-compose.override.yaml` (git-ignored) — compose picks it up automatically.

## Environment variables

See `.env.example`: Keycloak DB bootstrap admin and `JC_CLIENT_SECRET`, the two
PostgreSQL databases, MongoDB, Kafka port, and `INTERNAL_API_KEY`. Secrets have no
defaults: compose fails fast with a readable error when a required value is missing.
