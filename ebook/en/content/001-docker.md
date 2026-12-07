# What is Docker

Docker is a tool that packages an application together with everything it needs to run, and then runs that package the same way on any machine. This chapter explains what a container is, how Docker works under the hood, and what people use it for, so the commands in the rest of the book make sense.

## The problem Docker solves

An application rarely runs on its own. A small web app may need a specific Python version, a few system libraries, some environment variables and a database. On your laptop everything works. On a colleague's laptop, the test server or production, one of those pieces is a little different, and the app breaks. This is the classic "it works on my machine" problem.

Docker solves it by putting the application and its dependencies into one unit called an **image**. You build the image once, and every machine that runs it gets the same files, the same libraries and the same settings. A running copy of an image is called a **container**.

## What a container is

A container is a normal process on a Linux machine with a few extra limits around it:

- **Namespaces** give the process its own view of the system: its own file system, process list, network interfaces and hostname. Inside the container, your app looks like the only thing running.
- **Control groups (cgroups)** limit how much CPU, memory and other resources the process can use.

There is no second operating system inside a container. All containers on a host share the host's Linux kernel. This is why a container starts in a fraction of a second and uses only the memory its app needs.

On macOS and Windows there is no Linux kernel, so Docker Desktop runs a small Linux virtual machine in the background and runs your containers inside it.

## Containers and virtual machines

A virtual machine (VM) emulates a whole computer. Each VM boots its own operating system with its own kernel. Containers share one kernel and only package the app and its files.

```text
        Virtual machines                         Containers

+---------+ +---------+ +---------+    +---------+ +---------+ +---------+
|  App A  | |  App B  | |  App C  |    |  App A  | |  App B  | |  App C  |
|  Libs   | |  Libs   | |  Libs   |    |  Libs   | |  Libs   | |  Libs   |
| Guest OS| | Guest OS| | Guest OS|    +---------+ +---------+ +---------+
+---------+ +---------+ +---------+    |         Docker Engine           |
|           Hypervisor            |    +---------------------------------+
+---------------------------------+    |      Host OS (Linux kernel)     |
|             Host OS             |    +---------------------------------+
+---------------------------------+    |            Hardware             |
|            Hardware             |    +---------------------------------+
+---------------------------------+
```

| | Containers | Virtual machines |
|---|---|---|
| Kernel | Shared with the host | Own kernel per VM |
| Start time | Under a second | Tens of seconds to minutes |
| Size | Megabytes | Gigabytes |
| Isolation | Process level | Hardware level, stronger |
| Typical use | Packaging and running apps | Running a different OS, strong separation |

The two work well together. Most cloud servers that run containers are themselves VMs.

## Images and containers

An **image** is a read-only template. It holds a file system (for example a small Debian or Alpine Linux plus your app) and some settings, such as which command to run on start. Images are built in layers, and you will learn how to write your own in the Dockerfile chapter.

A **container** is a running instance of an image. Docker adds a thin writable layer on top of the image, so the container can change files without touching the image. You can start many containers from the same image:

```text
                   +------------------+
                   | image nginx:1.30 |   read-only, shared
                   +------------------+
                   /        |         \
          +--------+   +--------+   +--------+
          | web-1  |   | web-2  |   | web-3  |   each has its own
          +--------+   +--------+   +--------+   writable layer
```

When you remove a container, its writable layer is gone. Data that must survive goes into a volume, which the Volumes and Storage chapter covers.

Images are stored and shared through a **registry**. Docker Hub is the default public registry. Companies often run private registries as well.

## How Docker works

When you type a `docker` command, several programs work together:

```text
  you
   |
   v
+------------+   REST API    +-----------------------------------+
| docker CLI | ------------> | dockerd (Docker Engine)           |
+------------+  unix socket  |   images, networks, volumes, API  |
                             +-----------------------------------+
                                  |                      |
                                  v                      v
                             +-----------+         +-----------+
                             | containerd|         | registry  |
                             | (images,  | <-----> | Docker Hub|
                             | lifecycle)|  pull   +-----------+
                             +-----------+
                                  |
                                  v
                             +-----------+
                             |   runc    | starts the container process
                             +-----------+
```

- **Docker CLI** (`docker`): the command-line client. It sends your request to the daemon over a Unix socket (`/var/run/docker.sock`) or over the network.
- **Docker Engine** (`dockerd`): the daemon that runs in the background. It manages images, containers, networks and volumes, and it serves the Docker API.
- **containerd**: a container runtime that pulls and stores images and manages the life cycle of containers. New installs also use containerd to store images (the "containerd image store").
- **runc**: a small low-level tool that talks to the Linux kernel to create the namespaces and cgroups and start the process.
- **Registry**: a server that stores images, such as Docker Hub.

Docker images follow the **OCI** (Open Container Initiative) standards, so the same image also runs with other tools such as Podman or Kubernetes.

You can see these parts on your own machine. `docker version` shows the client, the engine, containerd and runc:

```bash
docker version
```

```text
Client: Docker Engine - Community
 Version:           29.10.1
 API version:       1.57
 Go version:        go1.27.4
 Git commit:        c48360f
 Built:             Tue Nov 24 19:48:00 2026
 OS/Arch:           linux/arm64
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          29.10.1
  API version:      1.57 (minimum version 1.40)
  ...
 containerd:
  Version:          v2.4.2
 runc:
  Version:          1.5.3
  GitCommit:        v1.5.3-0-g46365c6
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
```

`docker info` shows how the engine is set up. The output is long, so here is a shortened version:

```bash
docker info
```

```text
Client: Docker Engine - Community
 Version:    29.10.1
 Context:    default
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.39.1
    Path:     /usr/local/libexec/docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v5.8.0
    Path:     /usr/local/libexec/docker/cli-plugins/docker-compose

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 1
 Server Version: 29.10.1
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Cgroup Version: 2
 ...
 Operating System: Alpine Linux v3.24 (containerized)
 Architecture: aarch64
 CPUs: 16
 Total Memory: 22.52GiB
 Docker Root Dir: /var/lib/docker
```

The `io.containerd.snapshotter.v1` line means the engine stores images with containerd. Your numbers, operating system and architecture will differ.

## Docker Engine and Docker Desktop

**Docker Engine** is the open-source daemon, CLI and plugins described above. It runs natively on Linux and is what you install on servers. It is free to use.

**Docker Desktop** is an application for macOS, Windows and Linux. It runs Docker Engine inside a small Linux VM and adds a graphical dashboard, Docker Compose, Buildx, Kubernetes, Docker Scout and Docker's AI tools in one installer. It is free for personal use, education, open source and small businesses, but larger companies need a paid subscription. The next chapter covers both.

The `docker` commands in this book work the same way with either one.

## What people use Docker for

- **Local development**: run PostgreSQL, Redis or a message queue with one command, without installing them on your laptop. Remove them when you are done.
- **The same app in every environment**: build one image, then run that exact image in development, testing and production.
- **CI pipelines**: run tests in a clean container on every commit, so builds do not depend on what is installed on the CI server.
- **Several versions side by side**: run Node.js 24 for one project and Node.js 26 for another on the same machine, with no conflicts.
- **Deployment**: most cloud platforms and Kubernetes run OCI images, so a Docker image is a common way to ship an app.
- **Trying software safely**: start a tool in a container, test it, and delete it without leaving files behind on your system.

## Summary

- An image is a read-only package of an app and its dependencies. A container is a running instance of an image.
- Containers share the host's kernel, which makes them much lighter than virtual machines.
- The `docker` CLI talks to `dockerd`, which uses containerd and runc to run containers and pulls images from registries.
- Docker Engine runs on Linux servers. Docker Desktop bundles it with extra tools for macOS, Windows and Linux desktops.

In the next chapter you will install Docker and run your first container.
