# Docker CLI and the Container Lifecycle

## TL;DR

- An **image** is a read-only template; a **container** is a running (or stopped) instance of it.
- `docker run` is shorthand for pull (if missing), create and start.
- A stopped container still exists and still occupies disk until you remove it.
- Use `docker ps -a` to see everything, `docker logs` to debug, and `docker rm` to clean up.
- Prefer `--rm` for throwaway containers and named volumes for anything you need to keep.

## Why it matters

Most Docker confusion comes from mixing up images, containers and lifecycle states. Once you can see the pull -> create -> start -> stop -> remove path clearly, the CLI stops feeling like a pile of flags.

The lifecycle also explains the surprises. "It restarted by itself" is a restart policy. "The data vanished" is the writable layer. "Port already in use" is a leftover container. Each maps to one part of the lifecycle.

## Core concepts

### Images vs containers

| Thing | What it is | Mutable? | Created by |
| --- | --- | --- | --- |
| Image | Layered read-only filesystem + metadata | No | `docker build`, `docker pull` |
| Container | A process with an isolated view, plus a thin writable layer | Yes (writable layer) | `docker create`, `docker run` |

An image is a stack of layers; a container adds one writable layer on top. Two containers from the same image share the image layers and never see each other's writable layer.

### Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Created: docker create
  Created --> Running: docker start
  Running --> Stopped: docker stop
  Stopped --> Running: docker start
  Stopped --> [*]: docker rm
  Running --> [*]: docker rm -f
```

`docker run` performs pull (if the image is absent), create and start in one step. `docker run` never reuses an existing container; it always creates a new one.

### Restart policies

A container can come back automatically after the host reboots or the process exits:

| Policy | Behaviour |
| --- | --- |
| `no` | Never restart (default) |
| `on-failure[:max]` | Restart only on a non-zero exit, optionally capped |
| `always` | Always restart, including after daemon restart |
| `unless-stopped` | Like `always`, but respects a manual stop |

`always` on a container that crashes immediately leads to a restart loop. Read `docker logs` and `docker inspect` before assuming the policy is the problem.

### `docker run` flags worth memorizing

| Flag | Meaning |
| --- | --- |
| `-d`, `--detach` | Run in the background |
| `-it` | Interactive terminal (`-i` stdin + `-t` tty) |
| `--rm` | Delete the container when it exits |
| `--name` | Give the container a stable name |
| `-p host:container` | Publish a container port on the host |
| `-e KEY=value` | Set an environment variable |
| `-v source:target[:ro]` | Mount a volume or bind mount |
| `--network` | Attach to a Docker network |
| `--restart` | Restart policy |
| `--memory`, `--cpus` | Resource limits |

### `run` vs `exec` vs `attach`

- `docker run` creates a **new** container from an image.
- `docker exec` runs an **extra process** inside an existing running container.
- `docker attach` connects your terminal to the container's main process (PID 1), which is rarely what you want; `exec` is safer.

## Commands and examples

```bash
# Client and daemon information
docker version
docker -v
docker info

# Images
docker pull nginx:1.27-alpine
docker images
docker images -q

# Containers: running only, then all
docker ps
docker ps -a

# Filter by name
docker ps -a --filter name=web

# Create without starting, then start
docker create --name web nginx:1.27-alpine
docker start web

# Run a shell inside a running container
# The shell must exist in the image; alpine has sh, not bash
docker exec -it web sh

# Graceful stop: SIGTERM, then SIGKILL after the timeout
docker stop -t 10 web

# Logs (also works on a stopped container)
docker logs web
docker logs -f --tail 100 web

# Low-level details as JSON
docker inspect web

# Remove a stopped container; -f kills a running one
docker rm web
docker rm -f web

# Remove an image; -f forces removal even when stopped containers reference it
docker rmi nginx:1.27-alpine
docker rmi -f nginx:1.27-alpine

# Remove unused images
docker image prune

# One-shot run
docker run -d --name web -p 8080:80 nginx:1.27-alpine
docker run --rm -it ubuntu:24.04 bash

# Restart policy and limits
docker run -d --name api --restart unless-stopped \
  --memory 256m --cpus 0.5 nginx:1.27-alpine

# See why a container exited
docker inspect --format '{{.State.ExitCode}} {{.State.Error}}' api
```

### Linux process commands worth knowing

These are host/Linux process tools, useful when you are inside a container or debugging:

```bash
ps a    # processes associated with a terminal, for all users
ps -A   # all processes
ps x    # include processes without a controlling terminal (background)
ps u    # user-oriented format: owner, CPU, memory
```

Inside a container, `ps` only shows processes in that container's PID namespace. PID 1 is the container's entrypoint, not the host init. That matters for signal handling: PID 1 must forward or handle `SIGTERM`, or `docker stop` will eventually `SIGKILL` it.

### PID 1 and graceful shutdown

When you run a shell script as PID 1, it may not forward signals to the process it started. Prefer:

- an `exec` form in the entrypoint (for example `exec nginx -g 'daemon off;'`),
- a tiny init such as `tini` with `docker run --init`,
- or a process that handles `SIGTERM` itself.

## Gotchas

- **A stopped container is not deleted.** Use `docker ps -a` and `docker rm` to clean up.
- **`docker run` is not just "start".** It creates a new container every time. Use `docker start` for an existing one.
- **Ports are `host:container`.** `-p 8080:80` means host 8080 -> container 80.
- **`docker rm` needs a stopped container** unless you pass `-f`.
- **`docker rmi -f` does not remove containers.** It forces image removal and can leave containers referencing a missing image; check first.
- **`docker system prune -a` removes stopped containers, unused networks, dangling images and build cache.** Do not run it casually.
- **`docker logs` shows stdout/stderr only**, not files written inside the container.
- **`docker exec` needs a running container** and a command that exists in the image.
- **`-t` on `docker stop` is a timeout**, not "force". The engine sends SIGTERM, waits, then SIGKILL.
- **Named containers cannot be reused.** A leftover container blocks a new `run` with the same `--name`.
- **The writable layer grows.** Large logs or temp files inside the container count against the container's disk; mount a volume for anything sizeable.

## Cheat sheet

| Goal | Command |
| --- | --- |
| List images | `docker images` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| Pull an image | `docker pull IMAGE:TAG` |
| Create + start | `docker run [flags] IMAGE` |
| Start existing | `docker start NAME` |
| Stop | `docker stop NAME` |
| Shell into container | `docker exec -it NAME sh` |
| Logs | `docker logs -f NAME` |
| Inspect | `docker inspect NAME` |
| Remove container | `docker rm NAME` |
| Remove image | `docker rmi IMAGE` |
| Clean unused images | `docker image prune` |
| Restart policy | `--restart unless-stopped` |
| Exit code | `docker inspect --format '{{.State.ExitCode}}' NAME` |

## Practice

1. Run nginx detached on port 8080, curl it, then stop and remove it.
2. Create a container without starting it, inspect its state, start it, exec into it, then remove it.
3. Run an Ubuntu container with `--rm`, exit the shell, and confirm no container remains.
4. Run a container with `--restart always` that exits immediately, observe the restart loop, then remove it.

## Further reading

- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [`docker run` reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [`docker ps` reference](https://docs.docker.com/reference/cli/docker/container/ls/)
- [`docker logs` reference](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Dockerfile `ENTRYPOINT` and PID 1](https://docs.docker.com/reference/dockerfile/#entrypoint)
