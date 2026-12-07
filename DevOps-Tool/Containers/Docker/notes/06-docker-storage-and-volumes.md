# Docker Storage and Volumes

## TL;DR

- A container's writable layer is deleted with the container. Persist data outside it.
- A **volume** is managed by Docker and stored under `/var/lib/docker/volumes/`.
- A **bind mount** maps an existing host path into the container.
- Volumes are better for data; bind mounts are better for live-editing config and source.
- `docker volume create`, not `docker create volume`, is the correct command.

## Why it matters

Databases, uploads and build caches all outlive a single container. If you store them in the container's writable layer, every `docker rm` destroys the data. Volumes also decouple storage from container lifecycle, which is required for upgrades and backups.

Storage choices also affect portability and security. A named volume travels with Docker's tooling; a bind mount depends on a host path and its permissions. Choosing the wrong one is the usual reason "the database lost everything" or "it works on my machine but not the server".

## Core concepts

### The writable layer

Every container gets a thin writable layer on top of its image layers. It is:

- fast for small writes,
- tied to the container,
- gone when the container is removed,
- not a good place for a database.

The write itself is copy-on-write: the first write to a file copies it from the image layer into the container layer. That is why heavy writes in the writable layer are slower and why a large file modified at runtime costs extra disk.

### Volume vs bind mount vs tmpfs

| | Volume | Bind mount | tmpfs |
| --- | --- | --- | --- |
| Managed by | Docker | You / the host | Docker (kernel memory) |
| Host location | `/var/lib/docker/volumes/<name>/_data` (Linux default) | Any host path | RAM |
| Created with | `docker volume create` | The directory must exist | `--tmpfs` or `--mount type=tmpfs` |
| Portable across hosts | Yes, with tooling | No, host-specific | No |
| Survives container removal | Yes | Yes (host path) | No |
| Best for | Databases, uploads, persistent state | Source code, config files, local development | Scratch data, caches |

A volume is the default choice for anything you want Docker to manage. A bind mount is the default when you want to edit files on the host and see them immediately in the container.

### How mounting works

- `-v myvol:/data` mounts a named volume at `/data`.
- `-v /host/path:/data` mounts a host directory at `/data`.
- `-v /host/path:/data:ro` makes the mount read-only.
- `--volumes-from other-container` reuses another container's volume mounts.

The `--mount` flag is more explicit and is preferred in scripts:

```bash
--mount type=volume,src=myvol,dst=/data
--mount type=bind,src=/host/path,dst=/data,readonly
```

The two forms differ in error behaviour. `-v` creates a missing host directory for a bind mount; `--mount type=bind` fails if the source does not exist. That makes `--mount` safer in automation.

### Volume drivers

Named volumes can use a driver other than the default `local`:

```bash
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=10.0.0.10,rw,nfsvers=4 \
  --opt device=:/exports/app-data \
  nfs-data
```

That is useful for shared storage, but it also moves the durability question to the remote server. The default `local` driver stores data on the host and is lost if the host is lost.

## Commands and examples

```bash
# Create and inspect volumes
docker volume create app-data
docker volume ls
docker volume inspect app-data

# Use a named volume
docker run -d --name db \
  -v app-data:/var/lib/postgresql/data \
  postgres:16-alpine

# Bind mount a host directory, read-only
docker run -d --name web \
  -v "$PWD/site:/usr/share/nginx/html:ro" \
  -p 8080:80 \
  nginx:1.27-alpine

# Equivalent explicit form
docker run -d --name web2 \
  --mount type=bind,src="$PWD/site",dst=/usr/share/nginx/html,readonly \
  -p 8081:80 \
  nginx:1.27-alpine

# tmpfs for scratch data
docker run --rm --tmpfs /tmp:size=64m alpine sh -c 'echo hi > /tmp/x && cat /tmp/x'

# Reuse another container's mounts
docker run --rm --volumes-from db alpine ls /var/lib/postgresql/data

# Back up a named volume into the current directory
docker run --rm \
  -v app-data:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/app-data.tgz -C /data .

# Restore a backup into a fresh volume
docker volume create app-data-restored
docker run --rm \
  -v app-data-restored:/data \
  -v "$PWD":/backup \
  alpine sh -c 'tar xzf /backup/app-data.tgz -C /data'

# Remove a volume (only when no container uses it)
docker volume rm app-data

# Remove all unused volumes (destructive; double-check first)
docker volume prune
```

The Linux path for a named volume:

```text
/var/lib/docker/volumes/<volume-name>/_data/
```

The path is an implementation detail. Do not edit files there directly while a container is using them; use a helper container or the application itself.

## Gotchas

- **`docker create volume` is invalid.** The command is `docker volume create`.
- **`docker rm` does not remove named volumes.** Remove them explicitly with `docker volume rm`.
- **`docker compose down -v` deletes named volumes.** That is data loss by design; omit `-v` when you want to keep the database.
- **Bind-mount paths are host-specific.** The same Compose file will not work unchanged on another machine.
- **Missing host paths behave differently.** `-v` creates a missing host directory; `--mount` with `type=bind` fails if the path does not exist.
- **Permissions follow numeric UID/GID.** A container user may not be able to write to a host directory owned by another UID. Fix ownership deliberately, not with `chmod 777`.
- **SELinux hosts need a label.** Use `:z` (shared) or `:Z` (private) on bind mounts when SELinux is enforcing.
- **`docker volume prune` removes unused volumes**, which may include data you intended to keep.
- **Docker Desktop uses a VM.** The "host path" is shared into that VM, so not every host path is available.
- **Anonymous volumes are easy to forget.** A `VOLUME` in a Dockerfile creates an anonymous volume at run time; `docker volume prune` eventually collects it.
- **A volume is not a backup.** Back it up with a helper container, and store the backup off the host.

## Cheat sheet

| Task | Command |
| --- | --- |
| Create a volume | `docker volume create NAME` |
| List volumes | `docker volume ls` |
| Inspect | `docker volume inspect NAME` |
| Use a named volume | `-v NAME:/path` |
| Bind mount | `-v /host/path:/path[:ro]` |
| Explicit mount | `--mount type=volume,src=NAME,dst=/path` |
| tmpfs | `--tmpfs /path:size=64m` |
| Reuse mounts | `--volumes-from CONTAINER` |
| Remove volume | `docker volume rm NAME` |
| Remove unused volumes | `docker volume prune` |
| Volume data path (Linux) | `/var/lib/docker/volumes/NAME/_data` |

## Practice

1. Run a Postgres container with a named volume, insert a row, remove the container, and start a new one on the same volume. Confirm the row survives.
2. Run nginx with a read-only bind mount and edit the HTML on the host. Confirm the change appears without a rebuild.
3. Back up the Postgres volume with the tar example, then restore it into a fresh volume.
4. Run the same container with `-v` and `--mount` pointing at a non-existent host path and compare the error behaviour.

## Further reading

- [Docker storage overview](https://docs.docker.com/engine/storage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
- [`docker volume` reference](https://docs.docker.com/reference/cli/docker/volume/)
- [Volume drivers](https://docs.docker.com/engine/storage/volumes/#use-a-volume-driver)
