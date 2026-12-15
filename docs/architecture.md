# Infrastructure architecture

## Scope and status

Gastely Infrastructure owns integrated orchestration and configuration. Compose currently implements only the two databases and Redis; application services and gateway are not integrated. The complete topology below is planned.

```mermaid
flowchart LR
    Client --> Web["Web / Nginx"]
    subgraph edge["edge network"]
        Web --> Auth[AuthService]
        Web --> Card[Card Service]
        Card -. JWKS .-> Auth
    end
    subgraph authdata["auth-data internal network"]
        Auth --> AuthDB[(Auth PostgreSQL)]
    end
    subgraph authcache["auth-cache internal network"]
        Auth --> Redis[(Auth Redis)]
    end
    subgraph carddata["card-data internal network"]
        Card --> CardDB[(Card PostgreSQL)]
    end
```

## Networks and isolation

The declared `edge` bridge is intended for application communication. `auth-data`, `auth-cache`, and `card-data` are internal bridges intended to isolate each data dependency. Internal networks restrict external connectivity but are not a complete service-to-service authorization policy. Future services must attach only to the networks they need, expose minimal ports, and use service DNS rather than fixed addresses.

## Persistence and existing environments

Compose-managed `auth-postgres-data`, `card-postgres-data`, and `auth-redis-data` volumes have no global names or external references. PostgreSQL data resides in `/var/lib/postgresql/data`; Redis data resides in `/data`. Existing data must not be reused, migrated, or removed implicitly; backups and any migration require a separate approved procedure. RSA keys are not stored in a declared volume; their secure persistent provisioning remains to be decided.

## Configuration and builds

`.env.example` is a template. A local `.env` must remain outside Git and supply required values and secrets; each environment needs its own protected configuration. Frontend runtime values are public. Build contexts are relative, configurable paths to independent local repositories; versioned registry images are a future option. No application build is defined yet.

The future Compose mapping must translate `AUTH_DB_NAME`, `AUTH_DB_USER`, and `AUTH_DB_PASSWORD` into PostgreSQL initialization variables and AuthService `DB_URL`, `DB_USER`, and `DB_PASSWORD`. Likewise, `CARD_DB_NAME`, `CARD_DB_USER`, and `CARD_DB_PASSWORD` must map to PostgreSQL initialization and Card Service `CARD_DB_URL`, `CARD_DB_USERNAME`, and `CARD_DB_PASSWORD`. Redis DNS and port must map to AuthService `REDIS_HOST` and `REDIS_PORT`. JWT variables and `ADMIN_REGISTRATION_TOKEN` map to AuthService as named. Card Service `AUTH_JWT_ISSUER` and `AUTH_JWT_AUDIENCE` must match AuthService `JWT_ISSUER` and `JWT_AUDIENCE`; `AUTH_JWK_SET_URI` must use the internal AuthService endpoint, independently of the issuer identifier. `AUTH_AUTHORIZED_TENANT_IDS` maps to Card Service; an empty list denies protected access. `GASTELY_TENANT_SLUG` is intended for the frontend's public `config.json` as `tenantSlug`.

AuthService's `prod` profile requires `OTLP_TRACING_ENDPOINT`; the observability deployment and endpoint remain undecided. No collector or placeholder endpoint is assumed.

## Data services

The official images `postgres:16.16-alpine3.24` and `redis:7.2.17-alpine3.22` pin compatible major and patch versions; tags may be updated by publishers and require periodic security review. The two PostgreSQL services use independent databases, users, passwords, networks, and volumes. No data service publishes a host port. Each has a healthcheck and `unless-stopped` restart policy.

For local use, copy `.env.example` to `.env` only if no local file exists, restrict it to the owner (mode 600), and set `AUTH_DB_NAME`, `AUTH_DB_USER`, `AUTH_DB_PASSWORD`, `CARD_DB_NAME`, `CARD_DB_USER`, and `CARD_DB_PASSWORD`. Use independent strong random credentials, never existing project credentials. Database initialization variables apply only to a new data directory; changing them does not change existing database credentials. Do not commit or print the file. Other template variables are not required to start these data services.

Redis uses AOF with `appendfsync everysec` and `noeviction`. AOF everysec can lose recent writes after a failure; a normal restart is not a power-loss recovery test. Under memory pressure, noeviction can reject writes. The existing AuthService configuration does not declare Redis authentication; Redis is unauthenticated and confined to its dedicated internal network for local development. Network isolation is not a substitute for authentication or transport security in deployment.

After preparing `.env`, the following commands were validated for the data services:

```sh
docker compose config --quiet
docker compose config --services
docker compose config --volumes
docker compose up -d --wait --wait-timeout 120 auth-postgres card-postgres auth-redis
docker compose ps
docker compose exec -T auth-redis redis-cli PING
```

`docker compose ps` reports health status. The PostgreSQL healthcheck verifies readiness, not authenticated access. TCP authentication and normal-restart persistence were tested separately with temporary data, which was removed afterward. Docker Compose 2.32.4 does not support `config --networks`; the declared topology was inspected separately.

## Future gateway

Nginx routing is planned as a temporary same-origin entry point. A separate API Gateway may replace or complement it later; its responsibilities and migration are not yet decided.
