# Infrastructure architecture

## Scope and status

Gastely Infrastructure owns integrated orchestration and configuration. Compose currently implements AuthService, two databases and Redis. Card Service, Web and gateway are not integrated. The complete topology below is planned.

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

Compose-managed `auth-postgres-data`, `card-postgres-data`, and `auth-redis-data` volumes have no global names or external references. PostgreSQL data resides in `/var/lib/postgresql/data`; Redis data resides in `/data`. Existing data must not be reused, migrated, or removed implicitly; backups and any migration require a separate approved procedure. RSA keys are kept in the ignored local environment file, not in a declared volume; production provisioning remains to be decided.

## Configuration and builds

`.env.example` is a template. A local `.env` must remain outside Git and supply required values and secrets; each environment needs its own protected configuration. Frontend runtime values are public. Build contexts are relative, configurable paths to independent local repositories; versioned registry images are a future option.

Compose maps `AUTH_DB_NAME`, `AUTH_DB_USER`, and `AUTH_DB_PASSWORD` to PostgreSQL initialization variables and AuthService `DB_URL`, `DB_USER`, and `DB_PASSWORD`. Redis DNS and port map to `REDIS_HOST` and `REDIS_PORT`; JWT variables and `ADMIN_REGISTRATION_TOKEN` map to AuthService as named. In the future, `CARD_DB_NAME`, `CARD_DB_USER`, and `CARD_DB_PASSWORD` must map to Card Service `CARD_DB_URL`, `CARD_DB_USERNAME`, and `CARD_DB_PASSWORD`. Card Service `AUTH_JWT_ISSUER` and `AUTH_JWT_AUDIENCE` must match AuthService `JWT_ISSUER` and `JWT_AUDIENCE`; `AUTH_JWK_SET_URI` must use the internal AuthService endpoint, independently of the issuer identifier. `AUTH_AUTHORIZED_TENANT_IDS` is intended for Card Service; an empty list denies protected access. `GASTELY_TENANT_SLUG` is intended for the frontend's public `config.json` as `tenantSlug`.

AuthService's Spring Boot 4 configuration does not require `OTLP_TRACING_ENDPOINT`. The Compose service explicitly disables both OTLP trace and metric export; a future observability deployment and endpoint remain undecided. No collector or placeholder endpoint is assumed.

Local JWT identity and secret handling are described in [secrets.md](secrets.md). The issuer is a stable token identifier, distinct from the JWKS retrieval URI.

## AuthService integration

`auth-service` builds from `AUTH_BUILD_CONTEXT` (default `../../authservice`) using the application's Dockerfile. The integration was built from AuthService commit `0e306960eb322480a33a642a5fdf3f1023df9f31`; the context is a local checkout and later builds use its current contents. Its Docker ignore file excludes local secrets. The image runs as a non-root user, exposes port 8080 only inside Docker, and joins `edge`, `auth-data`, and `auth-cache` but not `card-data`.

The service waits for healthy `auth-postgres` and `auth-redis`, maps `AUTH_DB_NAME`, `AUTH_DB_USER`, and `AUTH_DB_PASSWORD` to the AuthService datasource contract, and uses `auth-redis:6379`. JWT and platform-administrator variables listed in `.env.example` are required and passed individually. The `prod` profile retains Flyway and schema validation. Forwarded headers remain disabled by default. The readiness healthcheck uses `curl` on `/actuator/health/readiness`; it includes database and Redis health. Neither API nor administrative endpoints are published to the host.

OTLP trace and metric export are disabled independently, while tracing sampling is `1.0`; Actuator and Prometheus remain configured. Redis has no authentication in this local setup. This integration does not establish active network isolation or validate login or JWT issuance.

## Internal HTTP contracts

From a temporary client attached only to `edge`, Docker DNS resolved `auth-service`. The health, liveness, and readiness endpoints returned HTTP 200 and `UP` without component details. Readiness is configured to include PostgreSQL and Redis; dependency-failure behavior was not tested. Unauthenticated GET requests to Prometheus returned 401 with an `AdminToken` challenge and Problem Details; tested protected GET paths returned 401 with a Bearer challenge. The platform tenant-creation operation is POST and requires the platform administrator credential; it was not invoked.

`/v3/api-docs` returned OpenAPI 3.1 JSON containing the inspected authentication, tenant and membership paths, Bearer and platform-admin schemes, authentication and Problem Details schemas, and an `expiresIn` description in seconds. Swagger UI returned HTML. This was a partial contract comparison, not an exhaustive audit.

`http://auth-service:8080/.well-known/jwks.json` returned one public 3072-bit RSA signing key with `kid` `gastely-auth-key-01` and algorithm `RS256`, matching the provisioned public key. Future consumers should use that internal URI for JWKS retrieval and validate issuer `gastely-auth` and audience `gastely-api` separately. The configured JWT lifetime is `900000` milliseconds; actual token issuance and validation have not been tested.

After preparing the required local environment and starting the data services, build and start the service without recreating its dependencies:

```sh
docker compose build auth-service
docker compose up -d --no-deps --wait --wait-timeout 180 auth-service
docker compose ps
```

## Data services

The official images `postgres:16.16-alpine3.24` and `redis:7.2.17-alpine3.22` pin compatible major and patch versions; tags may be updated by publishers and require periodic security review. The two PostgreSQL services use independent databases, users, passwords, networks, and volumes. No data service publishes a host port. Each has a healthcheck and `unless-stopped` restart policy.

For local use, copy `.env.example` to `.env` only if no local file exists, restrict it to the owner (mode 600), and set `AUTH_DB_NAME`, `AUTH_DB_USER`, `AUTH_DB_PASSWORD`, `CARD_DB_NAME`, `CARD_DB_USER`, and `CARD_DB_PASSWORD`. Use independent strong random credentials, never existing project credentials. Database initialization variables apply only to a new data directory; changing them does not change existing database credentials. Do not commit or print the file. Compose interpolates the entire model even when targeting only data services, so the required AuthService JWT and administrator values must also be supplied for these commands.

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

## Auth persistence validation

AuthService uses the `authdb` database and `public` schema in the current local configuration. Flyway applies the versioned SQL migrations at startup and Hibernate uses `ddl-auto: validate`. The observed Flyway history contains successful versions V1 through V8, matching the migration filenames; startup reported validation success and an up-to-date schema. A controlled restart of AuthService preserved the history and the inspected column metadata, reconnected to PostgreSQL, and returned to readiness including Redis. This is not a test of volume recovery after an abrupt failure. Independent checksum verification and exhaustive schema comparison were not performed.

The current PostgreSQL initialization user is a superuser and is also used by the application. This is a local security limitation requiring a separate least-privilege design before deployment. The `Tenant` entity declares `name` unique, while the observed database has no unique constraint on `tenant.name`; Hibernate startup validation did not detect this mismatch. A separate AuthService schema and concurrency review is needed; no schema change was made here. Redis uses logical database 0 by default and has no local authentication, as noted above.

## Validation boundaries and remaining work

The local build succeeded and the AuthService process was observed as UID 999. The four configured services were healthy during integration review. PostgreSQL 16.16 and Redis 7.2.17 were observed; an isolated Redis test verified write, read, TTL and expiry, and removed its temporary key. Previously, temporary data survived normal restarts of the data services; this does not validate backups or disaster recovery.

Before production, replace the application's PostgreSQL superuser with a reviewed least-privilege approach, address Redis authentication and transport protection, validate backup and restoration, and review network enforcement. Active isolation tests, abrupt failures, exhaustive schema and OpenAPI comparisons, OTLP transport, tenant provisioning, real login, token issuance, cross-service JWT validation, refresh and logout remain untested. The AuthService schema mismatch belongs to that service. A reported forced termination of an AuthService Java test suite requires separate investigation; this infrastructure review did not independently verify that report. The local checkout build is not pinned; versioned images and reproducible delivery remain future work.

## Future gateway

Nginx routing is planned as a temporary same-origin entry point. A separate API Gateway may replace or complement it later; its responsibilities and migration are not yet decided.
