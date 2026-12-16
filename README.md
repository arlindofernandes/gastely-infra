# Gastely Infrastructure

Gastely Infrastructure is the independent repository for integrated orchestration and configuration of the Gastely platform. Application code, dependencies, Dockerfiles, and build processes remain in their respective repositories.

## Related repositories

- [AuthService](https://github.com/arlindofernandes/authservice)
- [Gastely Card Service](https://github.com/arlindofernandes/gastely-card-service)
- [Gastely Web](https://github.com/arlindofernandes/gastely-web)

## Planned infrastructure

The planned Docker Compose V2 setup will initially build from local application repositories, with versioned GHCR images considered later. It will include separate PostgreSQL instances, Redis dedicated to AuthService, segmented networks with internal DNS, independent named volumes, environment-based configuration, and local secrets outside Git. Minimal port exposure, health checks, Actuator, and an Nginx-served Angular application are planned. An independent API Gateway is intended for a later stage.

## Development status

Compose defines AuthService, two independent PostgreSQL instances and a dedicated Redis instance. Card Service, Web and the gateway are not integrated yet. AuthService is built from its local repository with the `prod` profile and internal readiness checks. See [architecture](docs/architecture.md) for configuration, startup, security limitations and outstanding decisions.
