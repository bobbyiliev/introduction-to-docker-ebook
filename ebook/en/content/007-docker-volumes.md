# Volumes and Storage

Containers are meant to be thrown away and replaced, but your data is not. This chapter shows where a container keeps its files, how to store data outside the container with volumes and bind mounts, and how to back that data up.

## Why container data is lost

Every container has its own writable layer on top of the image. Files you create in a container live in that layer, and the layer is deleted with the container:

```bash
docker run --name box alpine:3.25 sh -c "echo hello > /notes.txt; cat /notes.txt"
docker rm box
docker run --rm alpine:3.25 cat /notes.txt
```

```text
hello
box
cat: can't open '/notes.txt': No such file or directory
```

The second container starts from the clean image, so the file is gone. To keep data, you mount storage from outside the container into it. Docker has three kinds of mounts: volumes (storage that Docker manages), bind mounts (any folder of the host) and tmpfs mounts (memory).

## Named volumes

A volume is storage that Docker creates and manages. Create one, write a file into it from one container, and read it from another:

```bash
docker volume create notes
docker run --rm -v notes:/data alpine:3.25 sh -c "echo hello > /data/notes.txt"
docker run --rm -v notes:/data alpine:3.25 cat /data/notes.txt
```

```text
notes
hello
```

The first container is already removed, but the file is still in the volume. `-v notes:/data` means "mount the volume `notes` at `/data`". If the volume does not exist, `docker run` creates it, so `docker volume create` is optional.

`docker volume inspect` shows details such as where Docker stores the files:

```bash
docker volume inspect -f '{{ .Mountpoint }}' notes
```

```text
/var/lib/docker/volumes/notes/_data
```

Do not edit files under `Mountpoint` by hand. On Docker Desktop, that path is inside Docker's Linux VM and not on your Mac or Windows disk at all.

## Bind mounts

A bind mount puts a folder from your computer into the container. Both sides see the same files, and changes show up right away. Create a small web page and serve it with nginx:

```bash
mkdir site && cd site
echo "<h1>Hello from my laptop</h1>" > index.html
docker run -d --name site -p 8080:80 -v "$(pwd)":/usr/share/nginx/html nginx:1.30-alpine
curl http://localhost:8080
```

```text
<h1>Hello from my laptop</h1>
```

Edit the file on your computer with `echo "<h1>Edited on the host</h1>" > index.html` and run `curl` again. The container serves the new page at once, without a restart.

With `-v`, a source that starts with `/` or `.` is a host path. Anything else is a volume name.

### Which one to use

- Use a **named volume** for data the application owns: database files, uploads, caches. Docker manages it, it works the same on every machine, and it is fast on Docker Desktop.
- Use a **bind mount** when you need to share files with the host: source code during development, or a config file you edit on the host.

### Anonymous volumes

If you give `-v` only a container path, Docker creates a volume with a random name:

```bash
docker run --name anon -v /cache alpine:3.25 true
docker rm anon
docker volume ls
```

```text
DRIVER    VOLUME NAME
local     ca08f4946774d5bebe973a1512f2215afc8979712acb080438d2f0b10823142f
local     notes
```

The volume stays after the container is gone, and its name tells you nothing. Many images, such as `postgres`, declare a `VOLUME` in their Dockerfile, so each container you start without `-v` leaves one of these behind. `docker run --rm` removes the anonymous volumes of the container together with the container.

## `--mount` vs `-v`

`--mount` does the same job as `-v` with a longer syntax of `key=value` pairs. It is easier to read, and it is stricter. These two commands mount the same folder:

```bash
docker run -d -v "$(pwd)":/usr/share/nginx/html:ro nginx:1.30-alpine
docker run -d --mount type=bind,src="$(pwd)",dst=/usr/share/nginx/html,readonly nginx:1.30-alpine
```

The difference shows when the host folder does not exist. `-v` quietly creates an empty folder, which hides typos in the path. `--mount` stops with an error:

```bash
docker run --rm --mount type=bind,src=/root/missing,dst=/data alpine:3.25 ls /data
```

```text
docker: Error response from daemon: invalid mount config for type "bind": bind source path does not exist: /root/missing
```

The short `-v` form is fine for quick commands. Prefer `--mount` in scripts and documentation.

## Read-only mounts

When a container only needs to read data, mount it read-only with `:ro` (or `readonly` with `--mount`). A bug or an attacker in the container then cannot change it:

```bash
docker run --rm -v notes:/data:ro alpine:3.25 sh -c "echo x > /data/new.txt"
```

```text
sh: line 0: can't create /data/new.txt: Read-only file system
```

## tmpfs mounts

A tmpfs mount lives in the host's memory. It is fast and disappears when the container stops, which makes it a good place for temporary files and for secrets that must never be written to disk:

```bash
docker run --rm --tmpfs /scratch:size=64m alpine:3.25 df -h /scratch
```

```text
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    64.0M         0     64.0M   0% /scratch
```

tmpfs mounts only work on Linux containers.

## A database that keeps its data

Start PostgreSQL with a named volume, create a table, and add a row:

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql postgres:19
docker exec pg psql -U postgres -c "CREATE TABLE notes (id serial PRIMARY KEY, body text);" \
  -c "INSERT INTO notes (body) VALUES ('saved in a volume');"
```

```text
CREATE TABLE
INSERT 0 1
```

Now delete the container and start a new one with the same volume:

```bash
docker rm -f pg
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql postgres:19
docker exec pg psql -U postgres -c "SELECT * FROM notes;"
```

```text
 id |       body
----+-------------------
  1 | saved in a volume
(1 row)
```

The container is new, the data is not. This is also how you upgrade a database to a newer image tag of the same major version: replace the container and keep the volume.

>{notice} Since version 18, the official `postgres` image stores its data in a folder per major version, such as `/var/lib/postgresql/19/docker`. Mount the volume at `/var/lib/postgresql`. Older guides mount `/var/lib/postgresql/data`, which no longer matches the image.

## Backing up and restoring a volume

To back up a volume, run a throwaway container that mounts the volume and a host folder, and let it create a tar archive. Stop the database first, so the files do not change while you copy them:

```bash
docker stop pg
docker run --rm -v pgdata:/source:ro -v "$(pwd)":/backup alpine:3.25 \
  tar czf /backup/pgdata.tar.gz -C /source .
docker start pg
ls -lh pgdata.tar.gz
```

```text
-rw-r--r--    1 root     root        4.5M Dec  7 15:16 pgdata.tar.gz
```

To restore, unpack the archive into a new, empty volume and start a database on it:

```bash
docker volume create pgdata-copy
docker run --rm -v pgdata-copy:/target -v "$(pwd)":/backup alpine:3.25 \
  tar xzf /backup/pgdata.tar.gz -C /target
docker run -d --name pg-copy -e POSTGRES_PASSWORD=secret -v pgdata-copy:/var/lib/postgresql postgres:19
docker exec pg-copy psql -U postgres -c "SELECT * FROM notes;"
```

```text
 id |       body
----+-------------------
  1 | saved in a volume
(1 row)
```

The same steps move a volume to another machine: copy the archive and restore it there. For a database in production, also use the database's own tools, such as `pg_dump`, which make consistent backups while the server keeps running.

## Listing and removing volumes

`docker volume ls` lists volumes and `docker volume rm` removes one. Docker refuses to remove a volume that a container still uses, even a stopped one (`volume is in use`). Remove the container first with `docker rm -f pg-copy`, then the volume.

`docker volume prune` cleans up unused volumes, but by default it only removes **anonymous** volumes:

```bash
docker volume prune
```

```text
WARNING! This will remove anonymous local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
Deleted Volumes:
ca08f4946774d5bebe973a1512f2215afc8979712acb080438d2f0b10823142f

Total reclaimed space: 0B
```

Named volumes such as `notes` stay. `docker volume prune --all` removes unused named volumes too. Check `docker volume ls` before you run it, because a deleted volume cannot be brought back.

## Summary

- Files written inside a container are deleted with the container.
- Use named volumes for application data and bind mounts for files you share with the host.
- Prefer `--mount` in scripts, add `readonly` when the container only reads, and use tmpfs for temporary files.
- Back up a volume with a throwaway container and `tar`.

The Docker docs have more on [volumes](https://docs.docker.com/engine/storage/volumes/), [bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) and [tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/). The next chapter puts networks and volumes together in one file with Docker Compose.
