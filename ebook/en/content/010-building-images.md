# Building Images with BuildKit and Buildx

`docker build` runs on BuildKit, the build engine behind every image you have built so far. This chapter shows the BuildKit features that make builds faster and safer: cache mounts, build secrets, images for several CPU types, and Bake for projects with many images. The examples use the Flask app from the "Writing a Dockerfile" chapter.

## BuildKit and the build output

BuildKit is the default builder in Docker Engine and Docker Desktop. `docker build` is a short name for `docker buildx build`, where Buildx is the command-line plugin that talks to BuildKit. You do not need to set `DOCKER_BUILDKIT=1` any more.

In a terminal, the build output is a compact view that redraws itself. In CI logs, or with `docker build --progress=plain`, you get every line:

```text
...
#9 [5/6] RUN pip install --no-cache-dir -r requirements.txt
#9 1.671 Installing collected packages: markupsafe, itsdangerous, gunicorn, click, blinker, werkzeug, jinja2, flask
#9 1.992 Successfully installed blinker-1.9.0 click-8.5.1 flask-3.1.3 gunicorn-27.0.1 itsdangerous-2.2.0 jinja2-3.1.6 markupsafe-3.0.4 werkzeug-3.1.9
#9 DONE 2.1s
...
```

Each step gets a number (`#9`). `[5/6]` is the position of the step in the Dockerfile, the number after it on a log line is the seconds since the step started, and `DONE 2.1s` is its total time. A reused step shows `CACHED`. BuildKit runs independent steps at the same time, for example two stages of a multi-stage build, so lines from different steps can mix. Use plain output when a step fails and you need the full error.

## The build cache

The "Writing a Dockerfile" chapter showed the first rule: put the steps that change least at the top, so a code change does not rerun the dependency install. BuildKit keeps the cache inside the builder. `docker buildx du` shows its size, and `docker builder prune` deletes it when it gets too big.

On a CI runner the cache is often empty at the start of every job. To keep it, export the cache to a registry and import it in the next build. This works with the `docker-container` builder that you create later in this chapter, and with the `default` builder when it uses the containerd image store:

```bash
docker buildx build --builder multi --target prod \
  --cache-to type=registry,ref=localhost:5000/alex/myapp:buildcache,mode=max \
  --cache-from type=registry,ref=localhost:5000/alex/myapp:buildcache \
  -t localhost:5000/alex/myapp:2.2 --push .
```

With an empty local cache, this build imported every step from the registry:

```text
#5 importing cache manifest from localhost:5000/alex/myapp:buildcache
...
#9 [base 4/5] RUN --mount=type=cache,target=/root/.cache/pip     pip install -r requirements.txt
#9 CACHED
...
#13 exporting cache to registry
```

`mode=max` saves the layers of every stage, not only the final one. The "Docker in CI/CD" chapter uses the same idea with the GitHub Actions cache.

## Cache mounts

When `requirements.txt` changes, the install step runs again and pip downloads every package again. A cache mount gives a `RUN` step a folder that survives between builds but is never part of the image. Here is the Dockerfile for a copy of the app that also needs `pandas==3.1.2`:

```dockerfile
FROM python:3.15-slim
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
COPY . .
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Add a line to `requirements.txt` and build again. pip now uses the files from the last build instead of downloading them:

```text
#8 [stage-0 4/5] RUN --mount=type=cache,target=/root/.cache/pip     pip install -r requirements.txt
#8 1.049 Using cached pandas-3.1.2-cp315-cp315-manylinux_2_24_aarch64.manylinux_2_28_aarch64.whl (11.6 MB)
#8 1.147 Installing collected packages: urllib3, tzdata, numpy, markupsafe, ...
#8 DONE 5.4s
```

Without the cache mount, the same step took 8.0 seconds, and the downloads alone took 3.8 seconds instead of 1.1. The gap grows with slower networks and more packages. The image is also smaller, because the pip cache stays out of it: 439MB with the cache mount and 499MB without. Other tools have their own cache folder, such as `/root/.npm` for npm and `/root/.cache/go-build` for Go.

## Build secrets

A build sometimes needs a password or token, for example to download a private package. Never pass it with `ARG` or `ENV`. Save this as `Dockerfile.arg`:

```dockerfile
FROM alpine:3.25
ARG API_TOKEN
RUN test -n "$API_TOKEN" && echo "token received"
```

Build it and look at the history:

```bash
docker build -f Dockerfile.arg --build-arg API_TOKEN=s3cr3t-value -t leaky .
docker history leaky --no-trunc --format '{{.CreatedBy}}'
```

```text
RUN |1 API_TOKEN=s3cr3t-value /bin/sh -c test -n "$API_TOKEN" && echo "token received" # buildkit
ARG API_TOKEN=s3cr3t-value
...
```

Anyone who pulls the image can read the token. BuildKit warns about this during the build with the `SecretsUsedInArgOrEnv` check. Use a secret mount instead. Save this as `Dockerfile`:

```dockerfile
FROM alpine:3.25
RUN --mount=type=secret,id=api_token,env=API_TOKEN \
    test -n "$API_TOKEN" && echo "token received"
```

The secret exists only while that one `RUN` step runs. Pass it from an environment variable on your machine, or from a file with `src=`:

```bash
export API_TOKEN=s3cr3t-value
docker build --secret id=api_token,env=API_TOKEN -t safe .
```

Now `docker history safe` shows `RUN /bin/sh -c test -n "$API_TOKEN" && echo "token received"` with no value, and the token is in no layer. Without `env=`, the secret is a file at `/run/secrets/api_token`.

## Builders and drivers

A builder is a BuildKit instance that runs your builds, and `docker buildx ls` lists them. The `default` builder uses the `docker` driver and runs inside Docker Engine. The `docker-container` driver runs BuildKit in its own container, supports every BuildKit feature, and lets you run a newer BuildKit version than the one in Docker Engine. Create one:

```bash
docker buildx create --name multi --driver docker-container --driver-opt network=host
```

Pick it for one build with `--builder multi`. `network=host` lets it reach the registry on `localhost:5000` from the "Docker Images" chapter. A `docker-container` builder does not add its results to your local image list unless you add `--load`, so use it to push to a registry and keep the `default` builder for local builds.

## Multi-platform builds

A laptop with an ARM chip and a cloud server with an Intel or AMD chip need different images. `--platform` builds both and pushes them under one tag:

```bash
docker buildx build --builder multi --platform linux/amd64,linux/arm64 \
  -t localhost:5000/alex/myapp:2.0 --push .
docker buildx imagetools inspect localhost:5000/alex/myapp:2.0
```

```text
Name:      localhost:5000/alex/myapp:2.0
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:cb31e9e7f5b4eef074d6d2528d04a91a44ec7007ecf73fd2feabbd7fdbf712f3
...
  Platform:    linux/amd64
...
  Platform:    linux/arm64
...
```

The build for the other CPU type runs under QEMU emulation. Docker Desktop includes it. On a Linux server, install it once with `docker run --privileged --rm tonistiigi/binfmt --install all`. Emulation is slow for heavy compile steps, so for compiled languages it is faster to cross-compile, as the [multi-platform guide](https://docs.docker.com/build/building/multi-platform/) shows. With the containerd image store, the `default` builder can also build several platforms and keep them locally, and `docker image ls --tree` shows both.

## Build arguments and targets

An `ARG` before `FROM` can choose the base image, and named stages let you build different images from one Dockerfile. Save this as `Dockerfile`:

```dockerfile
ARG PYTHON_VERSION=3.15

FROM python:${PYTHON_VERSION}-slim AS base
WORKDIR /app
ENV PYTHONUNBUFFERED=1
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
COPY . .

FROM base AS dev
CMD ["flask", "--app", "app", "run", "--host", "0.0.0.0", "--debug"]

FROM base AS prod
RUN useradd --system app
USER app
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

`--target` stops at a stage, and `--build-arg` overrides the `ARG`. Without `--target`, Docker builds the last stage, `prod`.

```bash
docker build --target dev -t myapp:dev .
docker build --build-arg PYTHON_VERSION=3.14 -t myapp:py314 .
docker run --rm myapp:py314 python --version
```

```text
Python 3.14.10
```

## Bake

When a project builds several images, or one image with many flags, the commands get long. Bake reads the settings from a file. Save this as `docker-bake.hcl`:

```text
variable "TAG" {
  default = "dev"
}

group "default" {
  targets = ["app", "app-dev"]
}

target "app" {
  target    = "prod"
  platforms = ["linux/amd64", "linux/arm64"]
  tags      = ["localhost:5000/alex/myapp:${TAG}"]
}

target "app-dev" {
  target = "dev"
  tags   = ["localhost:5000/alex/myapp:dev"]
}
```

`docker buildx bake` builds the `default` group, both targets at the same time. Variables come from the environment:

```bash
TAG=2.1 docker buildx bake --builder multi --push
```

This builds and pushes `localhost:5000/alex/myapp:2.1` for both platforms, and `localhost:5000/alex/myapp:dev` for the platform of your machine only.

`docker buildx bake app` builds one target, and `--print` shows the final settings as JSON without building. Bake can also read `compose.yaml` and build all the images of a Compose project.

## Smaller images

Smaller images download faster and contain fewer packages with security problems. The base image matters most. These are the real sizes of the Python 3.15 variants and a distroless image:

```text
IMAGE                                       ID             DISK USAGE   CONTENT SIZE   EXTRA
python:3.15                                 011aa1ec1331       1.66GB          432MB
python:3.15-slim                            08a4c22c92b7        208MB         46.7MB
python:3.15-alpine                          0f9552bb2871       85.7MB         20.7MB
gcr.io/distroless/python3-debian13:latest   60f43344eca6        102MB         22.7MB
```

- **Full** (`python:3.15`): Debian with compilers and many tools. Use it as a build stage, not as the final image.
- **Slim** (`python:3.15-slim`): Debian with only what the language needs. A safe default.
- **Alpine** (`python:3.15-alpine`): the smallest, but it uses musl instead of glibc, so some packages need compiling or behave differently.
- **Distroless** (`gcr.io/distroless/...`): only the runtime, with no shell and no package manager. It ships the Python version of Debian (3.13 here) and has no version tags, so pin it by digest.
- **Docker Hardened Images** (`dhi.io/python`): free, open-source minimal images from Docker with few known vulnerabilities. You sign in with a Docker account to pull them. See the [DHI docs](https://docs.docker.com/dhi/).

After the base image, use multi-stage builds, keep `.dockerignore` up to date, clean package caches in the same `RUN` step, and use `docker history` to find the large layers.

## Summary

BuildKit gives you cache mounts for package downloads, `--cache-to` and `--cache-from` to keep the cache across machines, secret mounts instead of `ARG` for tokens, one tag for several CPU types with `--platform`, and Bake to keep long build commands in a file. See the [build cache docs](https://docs.docker.com/build/cache/) and the [Bake docs](https://docs.docker.com/build/bake/) for more. The next chapter shows how to find out what is wrong when a container or a build does not work.
