# Docker Compose

## TL;DR

- Compose defines a multi-container application in one YAML file on one host.
- The modern command is `docker compose` (v2 plugin), not `docker-compose` (v1).
- The preferred filename is `compose.yaml`; `docker-compose.yml` still works.
- Compose creates a project-scoped user-defined network, so services resolve each other by name.
- `docker compose down -v` removes volumes too. That is destructive.

## Why it matters

Running three `docker run` commands with matching networks, volumes and environment variables is error-prone and impossible to review. Compose makes the whole stack declarative, versionable and reproducible with one `up`.

Compose is also the on-ramp to orchestration. The concepts it introduces (services, projects, healthchecks, named volumes, dependency ordering) map directly onto what Kubernetes and Swarm do at a larger scale.

## Core concepts

### File shape

```yaml
services:
  <service-name>:
    image: <image>
    # or
    build:
      context: <path>
      dockerfile: <Dockerfile name>
    container_name: <name>
    ports:
      - "host:container"
    environment:
      KEY: value
    env_file:
      - .env
    volumes:
      - <host-path>:<container-path>
      - <volume-name>:<container-path>
    networks:
      - <network-name>
    depends_on:
      <service-name>:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 10s
      timeout: 3s
      retries: 3

volumes:
  <volume-name>:

networks:
  <network-name>:
```

The top-level `version:` key is obsolete in Compose v2. Omit it.

### The project

A Compose **project** is the unit of isolation. It is derived from the directory name unless you set it:

- the project name prefixes networks and volumes (`<project>_default`, `<project>_db-data`),
- `docker compose` commands act on one project at a time,
- `-p` or `COMPOSE_PROJECT_NAME` overrides the name.

Two projects with the same service names do not collide because their resources are namespaced. Two `up` calls in the same project do collide.

### Example: web + database

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD in .env}
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  db-data:
```

```bash
# .env (local only; never commit)
DB_PASSWORD=change-me
```

### What Compose creates for you

- A network named `<project>_default`, usually a user-defined bridge.
- Named volumes declared at the top level.
- Containers named `<project>-<service>-<index>` unless you set `container_name`.
- Labels that let Compose find and manage its own resources.

### Variable interpolation and precedence

Compose reads variable values in this order (highest first):

1. Shell environment.
2. `.env` in the project directory (unless `--env-file` is set).
3. `env_file:` inside the service, for the container's environment.
4. Defaults written as `${VAR:-default}`.

`.env` is for **interpolation** in the Compose file. To put a value into a container's environment, use `environment:` or `env_file:`.

### Override files and profiles

Compose merges multiple files when you pass `-f` more than once, and automatically merges `compose.override.yaml` if present:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

Profiles let optional services stay off until you ask for them:

```yaml
services:
  debug:
    image: busybox
    profiles: ["debug"]
```

```bash
docker compose --profile debug up -d
```

## Commands and examples

```bash
# Build images for services that use build:
docker compose build

# Run a one-off command in a service
docker compose run --rm web sh

# Build (if needed) and start everything in the background
docker compose up -d

# Use a non-default file
docker compose -f compose.prod.yaml up -d

# Merge the base file with an override
docker compose -f compose.yaml -f compose.override.yaml up -d

# Status
docker compose ps
docker compose ps -a

# Logs
docker compose logs -f web

# Execute in a running service
docker compose exec web sh

# Stop without removing
docker compose stop

# Stop and remove containers, networks and orphans
docker compose down --remove-orphans

# Also remove named volumes (destructive)
docker compose down --volumes --remove-orphans

# Restart one service after an image change
docker compose up -d --no-deps --build web

# Validate and render the final configuration
docker compose config
```

## Gotchas

- **`docker compose` vs `docker-compose`.** v1 is end-of-life; use the v2 plugin (`docker compose`).
- **Compose does not join `docker0`.** It creates a project-scoped network (`<project>_default`), which is why service names resolve.
- **`down --volume` is not the flag.** Use `--volumes` or `-v`.
- **`down -v` deletes named volumes.** Do not use it if the database data matters.
- **`depends_on` alone only controls start order.** It does not wait for the dependency to be ready. Use `condition: service_healthy` with a `healthcheck`, or retries in the app.
- **`container_name` blocks scaling.** With a fixed name, Compose cannot create multiple replicas of that service.
- **Relative bind-mount paths are relative to the Compose file**, not your shell's current directory.
- **The top-level `version:` key is obsolete** in Compose v2. Omit it.
- **Port collisions are common.** Change the host side of the mapping, not the container side.
- **`.env` is for interpolation, not container environment by itself.** Use `environment` or `env_file` to inject values into a service.
- **Orphan containers linger.** Renaming a service leaves the old container running until `--remove-orphans`.
- **Compose is single-host.** It does not schedule across machines; that is what Swarm or Kubernetes is for.

## Cheat sheet

| Task | Command |
| --- | --- |
| Build | `docker compose build` |
| Start detached | `docker compose up -d` |
| Stop and remove | `docker compose down` |
| Remove with volumes | `docker compose down -v` |
| Status | `docker compose ps -a` |
| Logs | `docker compose logs -f SERVICE` |
| Shell | `docker compose exec SERVICE sh` |
| One-off command | `docker compose run --rm SERVICE CMD` |
| Custom file | `docker compose -f FILE up -d` |
| Merge files | `docker compose -f A.yaml -f B.yaml up -d` |
| Enable a profile | `docker compose --profile NAME up -d` |
| Render config | `docker compose config` |
| Project name | `docker compose -p NAME ...` |

## Practice

1. Run the web + database example, connect from `web` to `db` by hostname, and confirm name resolution.
2. Change the host port, run `docker compose config`, and verify the rendered value.
3. Run `down`, then `down -v`, and observe the difference in volume persistence.
4. Add a failing healthcheck to `db` and confirm `web` waits instead of starting.

## Further reading

- [Docker Compose overview](https://docs.docker.com/compose/)
- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Compose CLI reference](https://docs.docker.com/reference/cli/docker/compose/)
- [Environment variables in Compose](https://docs.docker.com/compose/environment-variables/)
- [Compose profiles](https://docs.docker.com/compose/profiles/)
- [Compose startup order and healthchecks](https://docs.docker.com/compose/how-tos/startup-order/)
