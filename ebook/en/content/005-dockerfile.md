# Writing a Dockerfile

A Dockerfile is a text file with the steps to build an image. Docker reads it from top to bottom, and each step adds to the image. In this chapter you containerize a small Python web app and learn each instruction as you use it.

## The example app

Create a folder called `myapp`. Save this as `app.py`:

```python
import os

from flask import Flask

app = Flask(__name__)


@app.route("/")
def index():
    version = os.environ.get("APP_VERSION", "dev")
    return f"Hello from myapp {version}\n"


@app.route("/health")
def health():
    return "ok\n"
```

Save the dependencies as `requirements.txt`. You do not need Python on your machine, because Docker installs it inside the image.

```text
flask==3.1.3
gunicorn==27.0.1
```

## The Dockerfile

Save this as `Dockerfile` (no file extension) in the same folder:

```dockerfile
FROM python:3.15-slim
LABEL org.opencontainers.image.title="myapp"
WORKDIR /app
ENV PYTHONUNBUFFERED=1
RUN useradd --system app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
USER app
EXPOSE 8000
HEALTHCHECK --interval=10s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Build the image. The `.` at the end is the build context: the folder whose files Docker can copy into the image.

```bash
docker build -t myapp:1.0 --build-arg APP_VERSION=1.0 .
```

```text
[+] Building 5.1s (11/11) FINISHED                               docker:default
 => [internal] load build definition from Dockerfile                       0.0s
...
 => [1/6] FROM docker.io/library/python:3.15-slim@sha256:08a4c22c92b79ec8  0.1s
...
 => [2/6] WORKDIR /app                                                     0.6s
 => [3/6] RUN useradd --system app                                         0.3s
 => [4/6] COPY requirements.txt .                                          0.1s
 => [5/6] RUN pip install --no-cache-dir -r requirements.txt               3.0s
 => [6/6] COPY . .                                                         0.1s
 => exporting to image                                                     0.7s
...
 => => naming to docker.io/library/myapp:1.0                               0.0s
```

Run it and send a request:

```bash
docker run -d --name myapp -p 8000:8000 myapp:1.0
curl http://localhost:8000
```

```text
Hello from myapp 1.0
```

## The instructions

Here is what each instruction does, in the order it appears.

**FROM** sets the base image. Every Dockerfile starts with it. Pick an official image for your language with a specific tag, as the "Docker Images" chapter explains. The `-slim` variant is Debian with only the packages Python needs.

**LABEL** adds metadata as key-value pairs. The `org.opencontainers.image.*` keys are a standard that registries and tools understand.

**WORKDIR** creates a folder if needed and makes it the current directory for the next instructions and for the running container. Use it instead of `RUN cd /app`, which only lasts for that one `RUN` line.

**ENV** sets an environment variable for the build and for every container. `PYTHONUNBUFFERED=1` makes Python print logs right away, so `docker logs` shows them.

**RUN** runs a command at build time and saves the result as a new layer. Here it creates a user and installs the Python packages, and `--no-cache-dir` keeps the pip download cache out of the image. When you install system packages, clean up in the same `RUN` line, so the files never end up in a layer:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

**COPY** copies files from the build context into the image. `COPY requirements.txt .` copies one file into the working directory, and `COPY . .` copies the whole context. **ADD** can also download a URL or unpack a local tar archive. Use `COPY` unless you need one of those features.

**ARG** defines a variable that only exists during the build. You set it with `--build-arg`, or it keeps its default. To keep the value in the running container, copy it into an `ENV`, as the Dockerfile does with `APP_VERSION`. Never pass passwords or tokens with `ARG` or `ENV`, because anyone with the image can read them. The "Building Images with BuildKit and Buildx" chapter shows build secrets.

**USER** switches to another user for the next steps and for the container. By default a container runs as root. With `USER app`, `docker exec myapp whoami` prints `app`. The "Security" chapter explains why this matters.

**EXPOSE** documents the port the app listens on. It does not publish the port: you still need `-p 8000:8000` with `docker run`.

**HEALTHCHECK** tells Docker how to test that the app works, not only that the process runs. Docker runs the command every 10 seconds, and a non-zero exit code counts as a failure. The slim image has no `curl`, so the check uses Python. The result shows up in `docker ps`:

```bash
docker ps --filter name=myapp
```

```text
CONTAINER ID   IMAGE       COMMAND                  CREATED          STATUS                    PORTS                                         NAMES
02bbedaa70c6   myapp:1.0   "gunicorn --bind 0.0…"   14 seconds ago   Up 13 seconds (healthy)   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp   myapp
```

## CMD and ENTRYPOINT

`CMD` is the default command of the container. Arguments after the image name in `docker run` replace it: `docker run --rm myapp:1.0 python --version` runs Python instead of gunicorn and prints `Python 3.15.2`.

`ENTRYPOINT` sets a command that always runs. When you use both, `CMD` becomes the default arguments for the `ENTRYPOINT`:

```dockerfile
ENTRYPOINT ["gunicorn"]
CMD ["--bind", "0.0.0.0:8000", "app:app"]
```

With these two lines in place of the `CMD` line, `docker run --rm myapp:entry --version` runs `gunicorn --version` and prints `gunicorn (version 27.0.1)`. Use `CMD` alone for most apps, and `ENTRYPOINT` when the image wraps one program.

Both instructions have two forms. The exec form is a JSON list: `CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]`. The shell form is plain text: `CMD gunicorn --bind 0.0.0.0:8000 app:app`. The shell form starts `/bin/sh -c`, so the shell becomes process 1 and your app runs as its child. `docker stop` sends the stop signal to process 1, the shell does not pass it on, and Docker kills the app after 10 seconds. In a test with this app, `docker stop` took 10.42 seconds with the shell form and 0.35 seconds with the exec form. Use the exec form.

## The .dockerignore file

Before a build, Docker sends the build context to the builder. `.dockerignore` lists files to leave out, with the same patterns as `.gitignore`. Save this as `.dockerignore`:

```text
.git
.venv
__pycache__
*.pyc
.env
Dockerfile
.dockerignore
```

This keeps the context small, and it keeps local files such as `.env` out of the image, even with `COPY . .`.

## Order the steps for the build cache

Docker caches each step. When a step and everything before it are unchanged, Docker reuses the saved layer. Once one step changes, every step after it runs again. That is why the Dockerfile installs the packages before it copies the code. Change the message in `app.py` and build again:

```bash
docker build -t myapp:1.1 --build-arg APP_VERSION=1.1 .
```

```text
[+] Building 0.5s (11/11) FINISHED                               docker:default
...
 => CACHED [2/6] WORKDIR /app                                              0.0s
 => CACHED [3/6] RUN useradd --system app                                  0.0s
 => CACHED [4/6] COPY requirements.txt .                                   0.0s
 => CACHED [5/6] RUN pip install --no-cache-dir -r requirements.txt        0.0s
 => [6/6] COPY . .                                                         0.2s
...
```

The package install is `CACHED`, and the build takes 0.5 seconds. With `COPY . .` before the install, every code change would install all packages again. Put the steps that change least at the top and your code near the bottom. The same idea works in every language: copy `package.json` and `package-lock.json` before `npm ci`, or `go.mod` and `go.sum` before `go mod download`.

## Multi-stage builds

Some builds need tools that the running app does not: compilers, header files, or a Node.js toolchain for front-end assets. A multi-stage build uses one stage to build and copies only the result into a small final stage. Save this as `Dockerfile.multi`:

```dockerfile
# Stage 1: install the dependencies with the full Python image
FROM python:3.15 AS build
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: copy only the virtual environment and the code
FROM python:3.15-slim
WORKDIR /app
RUN useradd --system app
COPY --from=build /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
COPY . .
USER app
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

The full `python:3.15` image has a compiler, so packages that need compiling install there. `COPY --from=build` takes the installed packages from the first stage, and nothing else from that stage ends up in the final image. Build it with `-f` to pick the file, and compare it with `myapp:fat`, the same app built in one stage on the full `python:3.15` image:

```bash
docker build -f Dockerfile.multi -t myapp:multi .
docker image ls myapp
```

```text
IMAGE         ID             DISK USAGE   CONTENT SIZE   EXTRA
myapp:1.0     2a70f0567d66        231MB         50.8MB   U
myapp:fat     b5149d085115       1.67GB          420MB
myapp:multi   98e7164c4bc6        235MB         50.9MB
```

The multi-stage image is about 8 times smaller than `myapp:fat`. For this app, `myapp:1.0` is about the same size, because Flask needs no compiler and the slim image is enough. Multi-stage builds pay off when the build needs tools the app does not, and most of all for compiled languages such as Go, where the final stage can hold a single binary.

## Generate a starting point with docker init

Docker Desktop includes `docker init`. Run it in a project folder and answer a few questions. It detects the language (Go, Python, Node, Java, Rust, PHP or ASP.NET Core) and writes a `Dockerfile`, a `compose.yaml`, a `.dockerignore` and a `README.Docker.md` that follow the practices in this chapter. Review the files and adjust them to your project. The command is not part of Docker Engine on Linux servers.

## Summary

`FROM`, `WORKDIR`, `COPY`, `RUN` and `CMD` are enough for most images. Add a non-root `USER`, a `HEALTHCHECK`, the exec form, a `.dockerignore`, and a step order that keeps the cache, and you have a good production Dockerfile. The [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) and the [building best practices](https://docs.docker.com/build/building/best-practices/) cover every instruction and option. The "Building Images with BuildKit and Buildx" chapter goes further with BuildKit: cache mounts, build secrets and images for several CPU types.
