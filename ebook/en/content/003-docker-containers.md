# Working with Containers

Running, watching and cleaning up containers is most of what you do with Docker day to day. This chapter covers the commands you will use all the time, then puts them together to serve a web page with nginx.

## Run your first container

`docker run` creates a container from an image and starts it. If the image is not on your machine yet, Docker pulls it from Docker Hub first:

```bash
docker run alpine:3 echo "Hello from a container"
```

```text
Unable to find image 'alpine:3' locally
3: Pulling from library/alpine
9da433b04da5: Pulling fs layer
...
9da433b04da5: Pull complete
Digest: sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
Status: Downloaded newer image for alpine:3
Hello from a container
```

`alpine:3` is the image and tag, and `echo "Hello from a container"` is the command to run inside it. The container exits as soon as its command finishes: a container lives only as long as its main process.

## The most useful `docker run` options

| Option | What it does |
|---|---|
| `-d` | Run in the background (detached) and print the container ID |
| `-it` | Interactive with a terminal, for shells |
| `--rm` | Remove the container when it exits |
| `--name web` | Give the container a name instead of a random one |
| `-p 8080:80` | Publish container port 80 on host port 8080 |
| `-e KEY=value` | Set an environment variable |

To get a shell inside a container, use `-it`, and add `--rm` so the container is deleted when you type `exit`. This example also sets an environment variable, the usual way to configure an app in a container:

```bash
docker run -it --rm -e GREETING="Hello, Alex" alpine:3 sh
```

```text
/ # cat /etc/alpine-release
3.25.0
/ # echo $GREETING
Hello, Alex
/ # exit
```

Long-running services such as web servers run in the background with `-d`. This starts nginx and publishes its port 80 on port 8080 of your machine:

```bash
docker run -d --name web -p 8080:80 nginx:1.30
```

```text
5e03245023136b511a908911c2c8ac52478aa50e836a8a205cdfbe06773232e8
```

Open `http://localhost:8080` in a browser and you see the nginx welcome page. The Networking chapter explains ports and container networks in detail.

## List containers

`docker ps` lists running containers. Add `-a` to include stopped ones:

```bash
docker ps -a
```

```text
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS                      PORTS                                     NAMES
5e0324502313   nginx:1.30   "/docker-entrypoint.…"   10 seconds ago   Up 10 seconds               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   web
a14d417cd9a1   alpine:3     "echo 'Hello from a …"   11 seconds ago   Exited (0) 10 seconds ago                                             nostalgic_davinci
```

The first `alpine` container still exists in the `Exited` state, with the random name `nostalgic_davinci`. Stopped containers stay until you remove them. You can refer to a container by its name or by the first few characters of its ID.

## Logs and exec

A container's logs are what its main process writes to standard output and standard error. `--tail 2` shows only the last two lines:

```bash
docker logs --tail 2 web
```

```text
2026/12/07 15:20:51 [notice] 1#1: start worker process 44
172.17.0.1 - - [07/Dec/2026:15:20:53 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.23.0" "-"
```

`docker logs -f web` follows the log and prints new lines as they arrive, until you press Ctrl+C.

`docker exec` runs another command inside a running container, which is how you look around in it or debug it:

```bash
docker exec web nginx -v
```

```text
nginx version: nginx/1.30.8
```

For a shell, use `docker exec -it web sh` (or `bash` if the image has it).

## Stop, start, restart and remove

```bash
docker stop web
docker start web
docker restart web
```

`docker stop` sends the main process a `SIGTERM` signal, waits up to 10 seconds, and then kills it. A stopped container keeps its files and settings, so `docker start` brings it back as it was.

`docker rm web` deletes a container. Docker refuses to remove a running container, so stop it first, or use `docker rm -f web` to stop and remove it in one step.

## Restart policies

A restart policy tells Docker what to do when a container exits or when the Docker daemon restarts, for example after a reboot.

| Policy | Behavior |
|---|---|
| `no` | Never restart (the default) |
| `on-failure[:N]` | Restart only when the exit code is not 0, at most N times |
| `always` | Always restart. A stopped container starts again when the daemon restarts |
| `unless-stopped` | Like `always`, but a container you stopped stays stopped |

This container fails on purpose. Docker restarts it three times and then gives up:

```bash
docker run -d --name flaky --restart on-failure:3 alpine:3 sh -c "echo starting; exit 1"
docker inspect --format "{{.RestartCount}}" flaky
```

```text
3
```

For services that should keep running, such as a web server, `unless-stopped` is a good default. Change the policy of an existing container with `docker update --restart unless-stopped NAME`.

## Limit memory and CPU

By default a container can use all the memory and CPU of the host. Set limits so one container cannot slow down everything else. `docker stats` shows the usage, and `--no-stream` prints it once instead of updating like `top`:

```bash
docker run -d --name limited --memory 256m --cpus 0.5 nginx:1.30
docker stats --no-stream limited
```

```text
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT   MEM %     NET I/O       BLOCK I/O   PIDS
f4044e5e45a4   limited   0.00%     10.84MiB / 256MiB   4.24%     736B / 126B   0B / 0B     17
```

`--cpus 0.5` allows at most half of one CPU core. When a container uses more memory than its limit, the kernel kills its process. The container stops with exit code 137, and `docker inspect` shows `OOMKilled` as `true`.

## Inspect a container

`docker inspect` prints everything Docker knows about a container as JSON: state, settings, mounts and network addresses. Use `--format` with a Go template to pick out single values:

```bash
docker inspect --format "{{.State.Status}}" limited
docker inspect --format "{{.HostConfig.Memory}}" limited
docker inspect --format "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" limited
```

```text
running
268435456
172.17.0.2
```

The memory limit is in bytes (256 MiB). Older guides use `{{.NetworkSettings.IPAddress}}`, which no longer works in Docker Engine 29, so use the `range` form above.

## Example: serve your own web page with nginx

Create a folder named `site` with an `index.html` file, then start nginx with that folder mounted over its default web root:

```bash
mkdir site
echo "<h1>Hello from nginx in Docker</h1>" > site/index.html
docker run -d --name mysite -p 8080:80 \
  -v "$(pwd)/site:/usr/share/nginx/html:ro" \
  --restart unless-stopped \
  nginx:1.30
curl -s http://localhost:8080
```

```text
<h1>Hello from nginx in Docker</h1>
```

Edit `site/index.html` and request the page again. The change shows up at once, because the container reads the files from your folder. The `-v` option creates a bind mount, and `:ro` makes it read-only inside the container, so nginx cannot change your files. The Volumes and Storage chapter explains bind mounts and named volumes.

## Clean up

Stopped containers, unused images and build cache take up disk space over time. `docker system df` shows how much:

```bash
docker system df
```

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          5         2         800.3MB   525.8MB (65%)
Containers      5         1         12.29kB   4.096kB (33%)
Local Volumes   0         0         0B        0B
Build Cache     0         0         0B        0B
```

`docker container prune` removes all stopped containers after asking you to confirm. `docker system prune` goes further:

```bash
docker system prune
```

```text
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all dangling images
  - unused build cache

Are you sure you want to continue? [y/N]
```

>{notice} Read the list before you answer `y`. A stopped container may hold data you still need. `docker system prune -a` also removes every image that no container uses, and `--volumes` deletes unused anonymous volumes with their data. Do not add `-f` to skip the question unless you are sure what it deletes.

You can now run, inspect and clean up containers. So far you have only used images from Docker Hub. The next chapter looks at images in more detail: tags, layers and registries.
