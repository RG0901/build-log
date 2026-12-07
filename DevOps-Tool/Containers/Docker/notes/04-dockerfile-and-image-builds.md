# Dockerfiles and Image Builds

## TL;DR

- A **Dockerfile** is a recipe; an **image** is the baked, layered result.
- Every instruction creates a layer that can be cached and reused.
- Order instructions from least to most frequently changed so the cache survives edits.
- `docker build -f` points at a **Dockerfile**, not an arbitrary text file.
- Multi-stage builds keep build tools out of the final image.
- Tag images explicitly and push them with a registry-qualified name.

## Why it matters

A Dockerfile is the difference between "it works on my machine" and a reproducible artifact. Most build problems are cache problems or context problems: the right file was copied in the wrong order, the build context was too large, or a secret leaked into a layer.

A good Dockerfile is also a security artifact. Pinned base images, a small runtime image and no secrets in layers reduce what an attacker can use after a breach.

## Core concepts

### Build context

The build context is the directory sent to the builder. `COPY` and `ADD` can only read from it.

```bash
# The final "." is the build context
docker build -t myapp:1.0 .
```

Use `.dockerignore` to keep the context small and to avoid copying secrets, `.git` or `node_modules`. A large context slows every build and can leak files you did not intend to ship.

### Layers and cache

- Each Dockerfile instruction creates a layer.
- Layers are read-only and content-addressed.
- If a layer's inputs and parent layers are unchanged, Docker reuses the cached layer.
- Changing an early instruction invalidates every later layer.

The cache key for `COPY` is the checksum of the copied files. The cache key for `RUN` is the command string plus the parent layer. That is why "copy manifests, install, then copy source" works: editing source only invalidates the final layers.

### Dockerfile instructions

| Instruction | Purpose | Notes |
| --- | --- | --- |
| `FROM` | Base image | Pin a tag or digest; avoid `latest` for reproducible builds |
| `RUN` | Run a command at build time, commit a layer | Chain commands with `&&`; clean caches in the same layer |
| `CMD` | Default runtime command | One effective value; overridable at `docker run` |
| `ENTRYPOINT` | Fixed runtime executable | Harder to override; pairs with `CMD` for default args |
| `EXPOSE` | Document the listening port | Informational only; does not publish the port |
| `COPY` | Copy from build context | Cannot read outside the context; `--chown` is available |
| `ADD` | Like `COPY`, plus URL and tar extraction | Prefer `COPY` unless you need those features |
| `WORKDIR` | Set the working directory | Creates the directory if missing |
| `ENV` | Set an environment variable | Persists at runtime; overridable with `-e` |
| `ARG` | Build-time variable | Visible in build history; not a secret store |
| `VOLUME` | Declare a mount point | Does not create a host path; Compose or `-v` supplies it |
| `USER` | Drop privileges for later instructions | Good practice for runtime images |
| `HEALTHCHECK` | Define a container health probe | Used by orchestrators and Compose |
| `LABEL` | Add image metadata | Do not put secrets here |

### `CMD` vs `ENTRYPOINT`

| | `CMD` | `ENTRYPOINT` |
| --- | --- | --- |
| Role | Default command or arguments | Executable that always runs |
| Override at run time | Replace the command after the image name | `--entrypoint` |
| Multiple values | Last one wins | Last one wins |
| Best pairing | Default args for an entrypoint | The fixed executable |

Use the exec form (`["nginx", "-g", "daemon off;"]`) so the process is PID 1 and receives signals. The shell form (`CMD nginx -g ...`) runs under `/bin/sh -c`, which may not forward `SIGTERM`.

### Multi-stage builds

A multi-stage build uses several `FROM` stages and copies only the artifacts you need into the final stage. The build tools and source stay behind.

```dockerfile
# Build stage
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Runtime stage
FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

The final image contains nginx and the built files, not Node, `npm` or `node_modules`. This shrinks the image and the attack surface.

## Commands and examples

### Example Dockerfile

```dockerfile
# Base image. Pin a tag for reproducibility.
FROM nginx:1.27-alpine

# Metadata
LABEL org.opencontainers.image.title="static-site"

# Runtime environment
ENV APP_ENV=production

# Working directory inside the image
WORKDIR /usr/share/nginx/html

# Copy only what the image needs, from the build context
COPY index.html .

# Documentation only; does not publish the port
EXPOSE 80

# Default process for the container
CMD ["nginx", "-g", "daemon off;"]
```

### Example `.dockerignore`

```text
.git
.gitignore
node_modules
*.md
Dockerfile
.dockerignore
```

### Build

```bash
# Build with a tag. The last argument is the build context.
docker build -t static-site:1.0 .

# Use a Dockerfile outside the context root.
# -f is the Dockerfile path; the last argument is still the context.
docker build -f docker/Dockerfile.prod -t static-site:prod .

# Build for a different CPU architecture (requires BuildKit)
docker build --platform linux/amd64 -t static-site:1.0 .

# Inspect layers and their sizes
docker history static-site:1.0
```

### Cache-friendly ordering

```dockerfile
# Copy dependency manifests first, install, then copy source.
# Source edits then do not invalidate the dependency layer.
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

### Chain `RUN` commands

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

Chaining matters because a separate `RUN rm -rf` would create a new layer; the deleted files still exist in the earlier layer and still count toward the image size.

### BuildKit cache mounts

With BuildKit (the default builder in current Docker), you can keep a package cache between builds without baking it into a layer:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
CMD ["node", "server.js"]
```

### Pass build-time values

```dockerfile
ARG NODE_VERSION=22
FROM node:${NODE_VERSION}-alpine
ARG BUILD_SHA=dev
ENV APP_BUILD_SHA=${BUILD_SHA}
```

```bash
docker build --build-arg NODE_VERSION=20 --build-arg BUILD_SHA="$(git rev-parse --short HEAD)" -t myapp:ci .
```

`ARG` values are visible in image history. Do not pass secrets as `ARG` or `ENV`; use a build secret mount instead.

### Tag and push to a registry

Image names follow `registry/namespace/repository:tag`. On Docker Hub the registry is implicit.

```bash
# Local tag
docker build -t static-site:1.0 .

# Registry-qualified tag (creates an alias, does not copy)
docker tag static-site:1.0 rg0901/static-site:1.0

# Authenticate (omit the registry for Docker Hub)
docker login

# Push
docker push rg0901/static-site:1.0

# Pull it back anywhere
docker pull rg0901/static-site:1.0
```

## Gotchas

- **`-f` is the Dockerfile path, not arbitrary text.** Pointing it at a random `.txt` file makes Docker parse that file as a Dockerfile and fail.
- **`COPY` cannot read outside the build context.** Move the file into the context or change the context.
- **A large context is slow.** Add `.dockerignore` before you wonder why builds take minutes.
- **`EXPOSE` does not publish a port.** Use `-p` or Compose `ports`.
- **`latest` is not a version.** Pin a tag or a digest for reproducible builds.
- **Secrets in `ENV`, `ARG` or `LABEL` end up in image metadata and layer history.** Use BuildKit secret mounts, not environment variables.
- **`CMD` is overridden by any command after the image name**; `ENTRYPOINT` is not.
- **Changing a file copied early invalidates later layers.** Copy manifests before source.
- **Rebuilds may reuse stale cache.** Use `--no-cache` when you need a clean build.
- **Architecture matters.** Use `--platform` when building for a different CPU architecture.
- **Deleting files in a later layer does not shrink the image.** The bytes remain in the earlier layer; clean up in the same `RUN`.
- **A shell-form `CMD` does not handle signals well.** Use the exec form.

## Cheat sheet

| Task | Command |
| --- | --- |
| Build | `docker build -t name:tag .` |
| Custom Dockerfile | `docker build -f path/Dockerfile -t name:tag context/` |
| Show layers | `docker history name:tag` |
| Tag for a registry | `docker tag local:tag registry/user/repo:tag` |
| Log in | `docker login` |
| Push | `docker push registry/user/repo:tag` |
| Pull | `docker pull registry/user/repo:tag` |
| Clean build | `docker build --no-cache -t name:tag .` |
| Build arg | `docker build --build-arg KEY=value .` |
| Target a stage | `docker build --target build .` |
| Different platform | `docker build --platform linux/amd64 .` |

## Practice

1. Build the static-site example, run it on port 8080, and change `index.html`. Rebuild and confirm the cache behaviour.
2. Move `COPY . .` above `RUN npm ci` in a sample Node Dockerfile and compare rebuild times.
3. Convert a single-stage Node image to a multi-stage build and compare the final image size with `docker images`.
4. Tag an image for Docker Hub, push it to a test repository, then pull it on another machine or after `docker rmi`.

## Further reading

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Build context](https://docs.docker.com/build/building/context/)
- [.dockerignore files](https://docs.docker.com/build/building/context/#dockerignore-files)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [BuildKit](https://docs.docker.com/build/buildkit/)
- [Docker Hub](https://hub.docker.com/)
