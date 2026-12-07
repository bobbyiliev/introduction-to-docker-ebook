# Docker Images

An image is the package that a container starts from. It holds the files, libraries and settings an application needs. In this chapter you pull, list, inspect, tag, push and remove images. The next chapter shows how to build your own.

## What an image is

An image is a stack of read-only layers. Each layer is a set of file changes: one layer may hold a base Debian system, the next one adds nginx, the next one adds a config file. When you start a container, Docker adds a thin writable layer on top. The container writes its changes there, and the image itself never changes.

```text
+------------------------------+
|  container layer (writable)  |  <- deleted with the container
+------------------------------+
|  COPY config files           |
|  RUN install nginx           |  <- image layers (read-only)
|  Debian base                 |
+------------------------------+
```

Images that use the same base layers share them on disk, so ten images built on the same base do not store it ten times. On new installs Docker keeps images in the containerd image store, which also lets one image hold versions for several CPU types.

## Pulling an image

`docker pull` downloads an image from a registry. The default registry is Docker Hub:

```bash
docker pull nginx:1.30
```

```text
1.30: Pulling from library/nginx
80c549134d00: Pulling fs layer
48fb00926fe4: Pulling fs layer
...
94acc79955d9: Pull complete
Digest: sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a19cdba3eac9e8b8cfc9
Status: Downloaded newer image for nginx:1.30
docker.io/library/nginx:1.30
```

Each line with a short ID is one layer. The last line shows the full name of the image. A full image name has these parts:

```text
docker.io / library / nginx : 1.30
registry    namespace  repo   tag
```

When you leave out the registry, Docker uses `docker.io`. Official images such as `nginx`, `python` and `postgres` live in the `library` namespace. Your own images on Docker Hub use your account name, for example `alex/myapp`.

`docker run` pulls an image on its own when it is not on your machine, so you only need `docker pull` when you want to download ahead of time or get a newer version of a tag.

## Listing images

```bash
docker pull nginx:1.30-alpine
docker image ls
```

```text
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:1.30          755983e0e0e5        260MB         64.8MB
nginx:1.30-alpine   8eb04fe3b385        103MB         29.6MB
```

`CONTENT SIZE` is the compressed size that is downloaded and pushed. `DISK USAGE` is the space the image takes on your disk after it is unpacked. A `U` in the `EXTRA` column means a container uses the image. `docker images` is an older name for the same command.

The `-alpine` variant is built on Alpine Linux instead of Debian and is less than half the size. Most official images offer several variants like this; the "Building Images with BuildKit and Buildx" chapter compares them.

## Tags and digests

A tag such as `1.30` is a name that points to one image. The image publisher can move a tag to a newer image at any time. The `nginx:1.30` tag moves to each new 1.30.x patch release, and `latest` moves to every new release.

A digest is the SHA-256 hash of the image content. It never changes: the same digest always gives the same bytes. You saw it in the pull output, and you can pull by digest:

```bash
docker pull nginx@sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a19cdba3eac9e8b8cfc9
```

If you do not give a tag, Docker uses `latest`. Avoid `latest` in Dockerfiles, Compose files and production. It does not mean "newest stable version", it is only a default name. Two machines that pull `latest` a week apart can get different major versions, and a rebuild can break with no change in your code. Use a specific tag such as `nginx:1.30`, `python:3.15-slim` or `postgres:19`. When you need the exact same bytes every time, for example in a production deploy, pin the digest as well.

## Inspecting an image

`docker image inspect` prints all the metadata of an image as JSON. Use `--format` to pick the fields you need:

```bash
docker image inspect nginx:1.30 --format '{{.Os}}/{{.Architecture}} {{.Config.Cmd}} {{.Config.ExposedPorts}}'
```

```text
linux/arm64 [nginx -g daemon off;] map[80/tcp:{}]
```

This shows the platform of the image, the command it runs by default and the port it listens on. Without `--format` you get the full JSON with environment variables, labels, the entrypoint and the list of layers.

`docker history` shows how an image was built, one line per Dockerfile instruction:

```bash
docker history nginx:1.30
```

```text
IMAGE          CREATED       CREATED BY                                      SIZE      COMMENT
755983e0e0e5   13 days ago   CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      13 days ago   STOPSIGNAL SIGQUIT                              0B        buildkit.dockerfile.v0
<missing>      13 days ago   EXPOSE map[80/tcp:{}]                           0B        buildkit.dockerfile.v0
<missing>      13 days ago   ENTRYPOINT ["/docker-entrypoint.sh"]            0B        buildkit.dockerfile.v0
...
<missing>      13 days ago   RUN /bin/sh -c set -x     && groupadd --syst…   86.5MB    buildkit.dockerfile.v0
...
<missing>      2 weeks ago   # debian.sh --arch 'arm64' out/ 'trixie' '@1…   109MB     debuerreotype 0.17
```

Read it from the bottom up. The Debian base adds 109MB, the `RUN` line that installs nginx adds 86.5MB, and instructions such as `CMD` and `EXPOSE` only change metadata, so they add 0B. Add `--no-trunc` to see the full commands. `<missing>` only means those layers were built on another machine.

## Multi-platform images

Official images are built for several CPU types. One tag points to an index with one image per platform, and Docker pulls the one that matches your machine. The `--tree` option of `docker image ls`, still marked experimental, shows them:

```bash
docker image ls --tree nginx:1.30
```

```text
IMAGE                   ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:1.30              755983e0e0e5        260MB         64.8MB
├─ linux/amd64          5fa52b9493cc           0B             0B
├─ linux/arm/v5         1692b6d429c7           0B             0B
├─ linux/arm/v7         0698cf533d7c           0B             0B
├─ linux/arm64/v8       5f00b1050bdf        257MB         61.9MB
├─ linux/386            d306ca9c571c           0B             0B
├─ linux/ppc64le        906ac0ac7454           0B             0B
├─ linux/riscv64        6e2fe8417972           0B             0B
└─ linux/s390x          9aadd88d13c5           0B             0B
```

This machine is an ARM64 computer (an Apple silicon Mac), so only `linux/arm64/v8` was downloaded. On a typical Intel or AMD server, Docker pulls `linux/amd64` from the same tag. To see the platforms of an image in a registry without pulling it, run `docker buildx imagetools inspect nginx:1.30`. The "Building Images with BuildKit and Buildx" chapter shows how to build multi-platform images yourself.

## Tagging and pushing to a registry

A registry stores images so that other machines can pull them. Docker Hub is the default, and cloud providers and GitHub offer their own. To practice without an account, run the official registry image on your machine:

```bash
docker run -d -p 5000:5000 --name registry registry:3
```

To push an image, give it a name that starts with the registry address. `docker tag` adds a new name to an existing image without copying anything:

```bash
docker tag nginx:1.30-alpine localhost:5000/alex/web:1.0
docker push localhost:5000/alex/web:1.0
```

```text
The push refers to repository [localhost:5000/alex/web]
fb5b8b427747: Pushed
b7b7681a13d1: Pushed
...
8b7018871fc0: Pushed
1.0: digest: sha256:4bd7abff67b3541b9f2ff905196b1f29d204c167c238af6f05f49f2fb061788f size: 2495

 Info -> Not all multiplatform-content is present and only the available single-platform image was pushed
         sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3 -> sha256:4bd7abff67b3541b9f2ff905196b1f29d204c167c238af6f05f49f2fb061788f
```

The `Info` note says that your machine only has the image for its own platform, so only that one was pushed. Ask the registry what it stores:

```bash
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/alex/web/tags/list
```

```text
{"repositories":["alex/web"]}
{"name":"alex/web","tags":["1.0"]}
```

Any machine that can reach the registry can now run `docker pull localhost:5000/alex/web:1.0`, with the address of your machine in place of `localhost`.

Docker Hub works the same way. Log in once, tag the image with your Docker Hub user name, and push:

```bash
docker login
docker tag nginx:1.30-alpine alex/web:1.0
docker push alex/web:1.0
```

`docker login` opens a browser page to confirm a one-time code. For scripts and CI, create a personal access token in Docker Hub and use it instead of your password.

You can also create an image from a running container with `docker commit`. Avoid it: nobody can see or repeat the steps that made the image. A Dockerfile, covered in the next chapter, records every step in a file you can keep in Git.

## Removing images and cleaning up

`docker image rm` removes an image by name or ID. When an image has several names, it only removes the name you give: `docker image rm localhost:5000/alex/web:1.0` prints `Untagged: localhost:5000/alex/web:1.0`, and the image itself stays as `nginx:1.30-alpine`. Docker refuses to remove an image while a container uses it, even a stopped one, so remove the container first.

Images pile up over time. `docker image prune` removes dangling images, which are old builds that lost their tag. Add `-a` to remove every image that no container uses:

```bash
docker image prune -a
```

```text
WARNING! This will remove all images without at least one container associated to them.
Are you sure you want to continue? [y/N] y
Deleted Images:
untagged: nginx:1.30
untagged: nginx:1.30-alpine
deleted: sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3
...
untagged: nginx@sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a19cdba3eac9e8b8cfc9
deleted: sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a19cdba3eac9e8b8cfc9
...

Total reclaimed space: 235.2MB
```

The `registry:3` image stays, because its container still uses it. To see how much space images, containers, volumes and the build cache use, run `docker system df`. The "Working with Containers" chapter covers `docker system prune`, which cleans all of them at once.

## Summary

An image is a stack of read-only layers with a name made of a registry, a repository and a tag. Use specific tags instead of `latest`, and pin a digest when you need the exact same image every time. You can now pull, inspect, tag, push and clean up images that other people built. The next chapter shows how to build your own with a Dockerfile.
