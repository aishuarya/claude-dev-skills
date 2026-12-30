---
name: docker-compose-selfhost
description: Package an application so others can self-host it with Docker Compose. Use when the user asks to containerise an app, write a Dockerfile or compose file, or prepare a repo for release.
---

# Docker Compose self-hosting

## Dockerfile

- Multi-stage build: build tools in the first stage, only the runtime in the last.
- Use trusted, small base images. Pin versions, ideally by digest, and automate updates.
- Run as a non-root user with an explicit UID. Use exec-form `CMD`.
- Copy dependency manifests before source to use the build cache. Prefer `COPY` to `ADD`.
- Put `apt-get update` and `install` in one `RUN`. Never put secrets in `ENV`, `ARG` or layers.
- One concern per container.
- Add a `.dockerignore` that excludes `.git`, `.env`, `node_modules` and build output.

## Compose

- Healthchecks on dependencies, with `depends_on: condition: service_healthy`.
- Named volumes for data.
- Publish only the ports users need. Keep the database internal.
- Read secrets from `.env`. Commit `.env.example` with no real values.

## Verify

Run `docker compose up --build` from a clean clone and open the app. Restart it and check the data is still there.
If Docker is not available, say the files are untested.

## README

State requirements, the start command, the URL, how to back up and how to upgrade.
