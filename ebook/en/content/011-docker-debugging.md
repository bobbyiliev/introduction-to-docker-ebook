# Troubleshooting and Debugging

Sooner or later a container will not start, a port will not answer, or a build will fail. This chapter walks through the most common problems with a real broken example for each, the error you will see, and how to fix it. The same few commands solve most of them: `docker ps -a`, `docker logs`, `docker inspect` and `docker exec`.

## A container that exits at once

A container lives only as long as its main process. When that process ends, the container stops. Start a Python container that fails on its first line:

```bash
docker run -d --name api python:3.15-slim python -c "import flask"
```

`docker ps` shows only running containers, so its list stays empty. Add `-a` to see stopped ones too, then read the logs:

```bash
docker ps -a
docker logs api
```

```text
CONTAINER ID   IMAGE              COMMAND                  CREATED         STATUS                    PORTS     NAMES
e2c115d4ecf0   python:3.15-slim   "python -c 'import f…"   2 seconds ago   Exited (1) 1 second ago             api
Traceback (most recent call last):
  File "<string>", line 1, in <module>
    import flask
ModuleNotFoundError: No module named 'flask'
```

The logs almost always tell you what went wrong. The exit code in the `STATUS` column tells you what kind of problem it is:

| Exit code | Meaning | Example |
|-----------|---------|---------|
| 0 | The process finished without an error. | `echo hello` printed and ended. A server must keep running in the foreground. |
| 1 | The app itself failed. | The `ModuleNotFoundError` above. Read the logs. |
| 125 | Docker could not create the container. | `docker run -p 99999:80 ...` gives `docker: invalid hostPort: 99999`. |
| 126 | The command exists but cannot run. | `exec: "/etc/hosts": permission denied` (not executable). |
| 127 | The command was not found. | `exec: "bash": executable file not found in $PATH` (Alpine has only `sh`). |
| 137 | The process was killed (signal 9). | Out of memory, `docker kill`, or `docker stop` after its 10 second timeout. |

When a container runs out of memory, the kernel kills it. Here a container with a 64 MB limit tries to use 512 MB:

```bash
docker run -d --name hog --memory 64m python:3.15-slim python -c "x = bytearray(512 * 1024 * 1024)"
docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' hog
```

```text
137 true
```

`OOMKilled` is `true`, so memory was the cause, and the logs are empty because the process had no chance to print anything. Raise the limit (see "Working with Containers") or find out why the app uses so much memory. If you see `137 false`, something else killed it, for example `docker stop` on an app that ignores the stop signal.

When the container stops too fast to look inside, start the same image with a shell instead of its normal command: `docker run --rm -it --entrypoint sh python:3.15-slim`.

## A port that does not answer

You publish a port, the container runs, but the request fails:

```bash
docker run -d --name web -p 8000:8000 python:3.15-slim python -m http.server 8000 --bind 127.0.0.1
curl -sS http://localhost:8000
```

```text
curl: (56) Recv failure: Connection reset by peer
```

The app listens on `127.0.0.1`, which inside a container means "only this container". Docker forwards the traffic to the container's network interface, where nothing listens. You can check which address the app uses by running `ss` from the `nicolaka/netshoot` tools image in the same network namespace as the container:

```bash
docker run --rm --network container:web nicolaka/netshoot:v0.17 ss -tln
```

```text
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      4096       127.0.0.1:8000      0.0.0.0:*
```

The fix is in the app's settings: listen on `0.0.0.0` (here `--bind 0.0.0.0`). Many frameworks default to `127.0.0.1` in development mode, for example `flask run` without `--host 0.0.0.0`. Also check the order in `-p`, which is `HOST:CONTAINER` (`docker port web` lists the published ports), that the container port is the one the app uses, and on a server, the firewall.

## Containers that cannot reach each other

On the default bridge network, containers can reach each other by IP address only, not by name:

```bash
docker run -d --name db -e POSTGRES_PASSWORD=example postgres:19
docker run --rm alpine:3.25 ping -c1 db
```

```text
ping: bad address 'db'
```

Put both containers on a user-defined network and Docker's DNS resolves the names (the "Networking" chapter explains networks in detail):

```bash
docker network create appnet
docker network connect appnet db
docker run --rm --network appnet nicolaka/netshoot:v0.17 dig +short db
```

```text
172.18.0.2
```

Compose creates such a network for you, so services find each other by service name. Two more mistakes are common: using `localhost` to reach another container (inside a container, `localhost` is the container itself), and connecting to the published host port instead of the container port. From another container, use `db:5432`.

## Permission denied on a bind mount

On Linux, a container that runs as a non-root user (see "Security") often cannot write to a folder you mount from the host:

```bash
mkdir data
docker run --rm --user 10001:10001 -v ./data:/data alpine:3.25 sh -c "id; ls -ldn /data; touch /data/report.txt"
```

```text
uid=10001 gid=10001 groups=10001
drwxr-xr-x    1 0        0                0 Dec  7 15:19 /data
touch: /data/report.txt: Permission denied
```

A bind mount keeps the owner and permissions of the host folder. Here the folder belongs to UID 0 (on your machine, probably your own UID, such as 1000), and the container runs as UID 10001. Linux compares numbers, not names. Fix it on the host by giving the folder to the container's UID:

```bash
sudo chown 10001:10001 data
docker run --rm --user 10001:10001 -v ./data:/data alpine:3.25 touch /data/report.txt
```

For tools you run on your own files, `--user "$(id -u):$(id -g)"` runs the container with your own UID instead.

Named volumes avoid most of these problems, because Docker copies the owner from the image when the volume is new (see "Volumes and Storage").

## Out of disk space

Images, stopped containers, volumes and build cache add up. `docker system df` shows where the space goes:

```bash
docker system df
```

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          11        0         2.814GB   2.594GB (92%)
Containers      0         0         0B        0B
Local Volumes   4         0         2.018GB   2.018GB (100%)
Build Cache     14        0         48.82MB   12.29kB
```

Clean up step by step. `docker system prune` removes stopped containers, unused networks, dangling images and build cache. `docker image prune -a` also removes every image no container uses; on the machine above it ended with `Total reclaimed space: 2.594GB`. `docker builder prune` clears the build cache. Be careful with `docker volume prune` and `docker system prune --volumes`: they delete data, such as your database files.

## Logs that fill the disk

The default `json-file` log driver keeps every line a container prints, forever. A container that prints in a loop wrote 1.5 GB of logs in 20 seconds in a test. Limit the size per container:

```bash
docker run -d --log-opt max-size=10m --log-opt max-file=3 nginx:1.30
```

Docker then keeps at most three files of 10 MB each. A better default for the whole host is the `local` driver, which rotates and compresses logs (100 MB per container by default). Set it in `/etc/docker/daemon.json` and restart Docker:

```json
{
  "log-driver": "local"
}
```

The change applies only to new containers. Docker Desktop has the same file in **Settings**, under **Docker Engine**. See [Configure logging drivers](https://docs.docker.com/engine/logging/configure/).

## Build failures

BuildKit prints the failing step, the error and the line of the Dockerfile. Here the file name in `COPY` has a typo:

```text
Dockerfile:3
--------------------
   1 |     FROM python:3.15-slim
   2 |     WORKDIR /app
   3 | >>> COPY requirement.txt .
   4 |     RUN pip install --no-cache-dir -r requirement.txt
   5 |     COPY app.py .
--------------------
ERROR: failed to build: failed to solve: failed to compute cache key: failed to calculate checksum of ref z2ywhs7l0dqbk3nnftm3c6oxa::gg3qeuxoornu7ycgzzzz93oep: "/requirement.txt": not found
```

Read the last line from its end: `"/requirement.txt": not found` means the file is not in the build context. Check the name, the folder you build from, and your `.dockerignore`. When a `RUN` step fails, the error shows the command's own output above this block, for example pip's `No matching distribution found for flask==9.9.9`.

Two flags help when the output is not enough. `--progress=plain` prints the full output of every step, instead of the collapsed view in a terminal. `--no-cache` runs every step again, for when a cached step hides a problem, such as an `apt-get update` from last month. Use both at once with `docker build --progress=plain --no-cache -t myapp .`.

## Look inside a container

`docker exec` runs a command in a running container. Use it to check files, settings and the network from the app's point of view:

```bash
docker run -d --name proxy nginx:1.30
docker exec proxy ls /etc/nginx/conf.d
```

```text
default.conf
```

`docker exec -it proxy bash` opens an interactive shell. `docker cp` copies files in and out, even from a stopped container or one without a shell:

```bash
docker cp proxy:/etc/nginx/conf.d/default.conf ./default.conf
```

Small images, such as Docker Hardened Images, often have no shell, so `docker exec -it proxy sh` fails. `docker debug proxy` (part of Docker Desktop) opens a shell with common tools such as `curl` and `vim` in any container or image, without changing the image. See the [docker debug reference](https://docs.docker.com/reference/cli/docker/debug/).

## Watch what Docker does

`docker events` prints what happens on the daemon in real time: containers start, die, get killed by OOM, and so on. Start it in a second terminal, then reproduce the problem in the first. Here it watches a container stuck in a restart loop:

```bash
docker events --filter container=flaky --filter event=die \
  --format '{{.Actor.Attributes.name}} died with exit code {{.Actor.Attributes.exitCode}}'
```

```bash
docker run -d --name flaky --restart on-failure:3 alpine:3.25 sh -c "echo starting; exit 3"
```

```text
flaky died with exit code 3
flaky died with exit code 3
flaky died with exit code 3
flaky died with exit code 3
```

If the Docker daemon itself does not start on Linux, check `sudo systemctl status docker` and its log with `sudo journalctl -u docker`.

## Compose tips

- `docker compose ps -a` lists all services, including the ones that exited.
- `docker compose logs -f web` follows the logs of one service; without a name you get all of them.
- `docker compose config` checks the file and prints the final configuration with variables filled in. A typo such as `prots:` instead of `ports:` gives an error that ends with `services.web.prots false schema`.
- `docker compose up --build` rebuilds images before starting, when your code changes do not show up.

To sum up: read `docker ps -a`, the logs and the exit code first, and most problems explain themselves. The next chapter uses what you learned so far to build, test and publish images automatically in CI/CD.
