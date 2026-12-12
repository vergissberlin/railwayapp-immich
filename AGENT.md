# AGENT.md

## Purpose
This file defines template-specific agent conventions for this Railway app.

## Scope
These rules apply to `railwayapp-immich`.
The workspace root `AGENT.md` also applies.

## Conventions
- Use Conventional Commits in English.
- Keep all documentation in English.
- Store credentials and local secrets in `.env` files, never commit them.
- `server/Dockerfile` and `machine-learning/Dockerfile` must always use the same Immich tag.
- Only change `postgres/Dockerfile` when the official Immich `docker-compose.yml` of a release does.

## Railway Checks
- Keep each `*/railway.toml` consistent with runtime behavior.
- Validate `healthcheckPath` (`/api/server/ping`) and `healthcheckTimeout` after changes.
- Read the Immich release notes for breaking changes before merging a major update.
