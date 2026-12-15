# Gastely Infrastructure Agent Instructions

## Scope

This repository owns integrated orchestration and configuration for Gastely services. Keep business and frontend code out; each application owns its Dockerfile, dependencies, source, and build process.

## Infrastructure and networking

- Use Docker Compose V2, explicit image versions, and clear, consistent service, network, and volume names. Never use `latest`.
- Prefer internal DNS over fixed IPs. Do not use localhost between containers or add `container_name` without demonstrated need.
- Keep configuration reproducible, avoid unnecessary services and abstractions, and document dependencies and startup requirements.
- Expose only necessary ports; isolate databases and Redis using segmented networks where appropriate. Bind development ports to loopback where needed. Do not weaken security to enable connectivity.

## Security and data

- Never commit or log secrets, passwords, tokens, or private keys. Examples must contain no real credentials or insecure default credentials.
- Preserve JWT, issuer, audience, and tenant validation. Treat issuer as a token identity distinct from the JWKS retrieval URI.
- Do not expose administrative endpoints by default. Preserve cryptographic identity across authorized container recreation and document local security limitations.
- Do not reuse external volumes without approval, remove volumes or databases without explicit authorization, run `docker compose down -v` or prune commands, or stop existing services without authorization. Treat migrations and imports as separate operations.

## Configuration

Document required and optional variables and validate required values where appropriate. Avoid insecure defaults and machine-specific absolute paths in tracked files. Preserve portability and treat frontend runtime configuration as public, never as a secret store.

## Validation

Inspect the diff and run `git diff --check`. When Compose exists, validate its configuration with `docker compose config --quiet` where appropriate, without printing resolved secrets. Validate health checks and internal communication when applicable. Distinguish static checks from live tests and report limitations and untested scenarios.

## Git and language

Use Conventional Commits. Do not stage, commit, push, rewrite history, or modify external repositories without explicit authorization. Preserve unrelated changes. Write technical files, identifiers, comments, documentation, and commits in English; report to the user in Brazilian Portuguese.
