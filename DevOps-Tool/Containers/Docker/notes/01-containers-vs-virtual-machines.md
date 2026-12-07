# Containers vs Virtual Machines

## TL;DR

- A **dedicated server** runs one workload on one operating system. Simple, but slow to provision and expensive to underuse.
- A **virtual machine** virtualizes hardware. Each VM carries a full guest OS, so isolation is strong but the overhead is large.
- A **container** isolates ordinary processes on the host kernel. It starts in milliseconds and shares the kernel with the host.
- Containers are a packaging and isolation tool, not a replacement for the VM security boundary.
- Use containers for application packaging and density; use VMs when you need hard multi-tenant isolation or a different kernel.

## Why it matters

Before containers, the smallest deployable unit was usually a VM. That meant every app paid for an OS: boot time, memory, patching and disk. Containers remove the guest OS from the equation. Understanding the difference explains why Docker images are small, why containers are fast, and where their limits are.

The distinction also drives architecture decisions. A team that treats containers as "tiny VMs" tends to run one process per container but still installs an init system, a supervisor and cron inside it. A team that understands the shared-kernel model writes one process per container, pushes state into volumes, and relies on the orchestrator for restarts.

## Core concepts

### Three ways to run a workload

| Model | What is virtualized | Isolation | Startup | Typical size | Best for |
| --- | --- | --- | --- | --- | --- |
| Dedicated host | Nothing | Full machine | Minutes | Whole machine | Legacy, licensing, max performance |
| Virtual machine | Hardware (CPU, RAM, disk, network) | Strong: separate kernel | Tens of seconds to minutes | GBs | Multi-tenant, different kernels, compliance |
| Container | Processes (namespaces, cgroups) | Process-level: shared kernel | Milliseconds to seconds | MBs | App packaging, microservices, CI |

A useful mental model: a VM virtualizes **hardware**, a container virtualizes the **operating system**. The VM asks a hypervisor for a fake CPU and disk; the container asks the host kernel for an isolated view of the same resources.

### How a container actually works

A container is not a small VM. It is one or more Linux processes with three kernel features applied:

- **Namespaces** give the process its own view of PID, network, mount, UTS, IPC, user and cgroup IDs.
- **cgroups** limit and account for CPU, memory, I/O and process count.
- **A layered filesystem** (overlayfs and friends) provides the container's root filesystem from image layers.

The kernel is the host's kernel. That is the source of both the speed and the main security caveat.

```mermaid
flowchart TB
  subgraph VM["Virtual machines"]
    A1[App] --> G1[Guest OS] --> H[Hypervisor] --> HW1[Physical hardware]
    A2[App] --> G2[Guest OS] --> H
  end
  subgraph CT["Containers"]
    B1[App] --> R[Container runtime] --> K[Host kernel] --> HW2[Physical hardware]
    B2[App] --> R
  end
```

On a modern Linux host the runtime stack is roughly:

```text
docker CLI  ->  dockerd  ->  containerd  ->  runc  ->  container process
```

- `dockerd` exposes the Docker API and manages images, networks and volumes.
- `containerd` is the lower-level container runtime that pulls images and manages lifecycle.
- `runc` is the small binary that actually creates the namespaces and cgroups and starts the process.
- The **OCI** (Open Container Initiative) specifications standardise the image format and the runtime interface, which is why images built with Docker run under Podman, containerd or Kubernetes.

### What a container is not

- **Not a security boundary by default.** The kernel is shared; a kernel exploit can escape.
- **Not a full OS.** There is no init, no background daemons and no persistent state unless you add them.
- **Not persistent.** The writable layer disappears with the container.
- **Not portable across architectures.** An `amd64` image needs emulation on `arm64`, and vice versa.

### What Docker adds on top

The kernel features existed before Docker. Docker made them usable:

- a standard **image format** (OCI),
- a **registry** for distribution,
- a **build** system (Dockerfile),
- a **CLI and API**,
- **networking and volumes** conventions.

Containers predate Docker by years (chroot, BSD jails, Solaris zones, LXC). Docker's contribution was packaging the whole developer experience around the kernel primitives.

## Commands and examples

```bash
# Check the client, server and runtime details
docker version
docker info

# Run a throwaway container
docker run --rm hello-world

# Prove the container shares the host kernel
docker run --rm alpine uname -a
# The kernel release matches the host, not a guest OS.

# Compare the host and container view
uname -r
docker run --rm alpine uname -r

# Look at PID 1 inside a container
docker run --rm alpine sh -c 'cat /proc/1/cmdline; echo'

# See the namespaces of a running container's process
docker run -d --name demo alpine sleep 300
docker inspect --format '{{.State.Pid}}' demo
sudo ls -l /proc/$(docker inspect --format '{{.State.Pid}}' demo)/ns/

# Confirm the cgroup limits applied to a container
docker run -d --name limited --memory 256m --cpus 1 alpine sleep 300
docker inspect --format '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}' limited

# Clean up
docker rm -f demo limited
```

On Docker Desktop for macOS or Windows, the "host" is a Linux VM managed by Docker Desktop, so the kernel you see belongs to that VM.

## Gotchas

- **The kernel is shared.** A kernel vulnerability can cross the container boundary. Run untrusted workloads in VMs or with stronger sandboxing.
- **Root in a container is close to root on the host** unless you use user namespaces, rootless mode or a hardened runtime. Do not treat a container as a security boundary by default.
- **Containers are ephemeral.** The writable layer disappears with the container; use volumes for data.
- **Windows and Linux containers differ.** A Windows container needs a Windows kernel; Linux containers on Windows run inside a VM.
- **Architecture matters.** An `amd64` image will not run natively on an `arm64` host.
- **One process per container is a guideline, not a law.** Some workloads legitimately run a supervisor, but most benefit from one main process and an orchestrator.
- **Containers do not replace configuration management.** You still need to patch the host kernel, the runtime and the image base.
- **Docker Desktop is not production.** It adds a VM and a GUI; production hosts on Linux run the engine directly.

## Cheat sheet

| Question | Answer |
| --- | --- |
| What is a container? | An isolated process (or group of processes) on the host kernel |
| What is an image? | A read-only, layered filesystem plus metadata used to create containers |
| Does a container have its own kernel? | No, it shares the host kernel |
| Does a VM have its own kernel? | Yes, each VM runs a guest OS |
| Fastest to start? | Container |
| Strongest isolation? | VM (or a sandboxed container runtime) |
| Where does container data go? | Volumes or bind mounts, not the writable layer |
| What standardises images and runtimes? | OCI |
| What actually starts the process? | `runc` (via `containerd`) |

## Practice

1. Run `docker run --rm alpine uname -a` and compare the kernel with `uname -a` on the host.
2. Run `docker run --rm -it ubuntu:24.04 sh`, then inspect `/proc/1/cmdline` and `mount` inside the container.
3. Start a container with `-d`, exec into it, then stop and remove it. Note which steps are required.
4. Start a container with `--memory 128m` and run a process that allocates more than that. Watch it get killed by the kernel's OOM handling.

## Further reading

- [Docker overview](https://docs.docker.com/get-started/docker-overview/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
- [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
- [Linux namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Linux cgroups](https://man7.org/linux/man-pages/man7/cgroups.7.html)
- [Open Container Initiative](https://opencontainers.org/)
