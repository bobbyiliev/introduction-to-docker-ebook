# Security

Containers share the kernel of the host, so a careless setup can give an attacker a path from your app to the whole machine. This chapter covers the settings that matter most: trusted and updated images, non-root users, fewer privileges, safe secrets, and image scanning. Each one is small, and together they make a big difference.

## Keep Docker and your images updated

Security fixes reach you only when you update. On Linux, update the Engine with the package manager you used in the "Installing Docker" chapter (`sudo apt-get update && sudo apt-get upgrade` on Ubuntu). Docker Desktop shows a notice in the Docker menu when an update is ready; you can change this in **Settings**, in the **Updates** section.

Your images need updates too. A base image such as `python:3.15-slim` gets patched releases under the same tag, but your image keeps the old layers until you rebuild it. Rebuild on a schedule and add `--pull` (`docker build --pull -t alex/myapp:1.4.0 .`) so Docker fetches the newest base image instead of using the cached one.

## Start from trusted base images

Everything in the base image ends up in your image, including its bugs. Pick base images from sources you trust:

- **Docker Official Images** such as `python`, `node`, `nginx` and `postgres` are reviewed and rebuilt by Docker when their packages get security fixes.
- **Docker Hardened Images (DHI)** are minimal images with very few packages, a non-root user by default, and often no shell. They are free and open source (Apache 2.0) since December 2025. They live on `dhi.io`, and you sign in with a free Docker account (`docker login dhi.io`) to pull them. See the [DHI docs](https://docs.docker.com/dhi/).

A tag can move: `python:3.15-slim` points to a new image after each rebuild. When you need the exact same image every time, pin it by digest. `docker image inspect --format '{{index .RepoDigests 0}}' python:3.15-slim` prints the digest of the image you have. Use it in the `FROM` line. The tag is there for people to read; Docker uses the digest:

```dockerfile
FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e
```

A pinned digest never gets security fixes by itself, so update it on purpose. Tools such as Dependabot or Renovate can open a pull request when a new digest appears.

## Run as a non-root user

By default, the process in a container runs as `root`. If an attacker breaks into your app, they are root inside the container, and one kernel bug away from root on the host. Create a user in the Dockerfile and switch to it with `USER`. Save this as `Dockerfile` next to a small `app.py`:

```dockerfile
FROM python:3.15-slim
RUN groupadd --gid 10001 app && \
    useradd --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app
WORKDIR /app
COPY --chown=app:app app.py .
USER app
CMD ["python", "app.py"]
```

A fixed UID and GID (`10001`) keep file ownership the same on every machine, which helps with volumes, and numbers above 10000 do not clash with users on most hosts. `COPY --chown` sets the owner while copying; a separate `RUN chown -R` would copy every file into a new layer. Put `USER` after the steps that need root, such as installing packages.

Build it and check who the process runs as:

```bash
docker build -t pyapp .
docker run --rm pyapp id
```

```text
uid=10001(app) gid=10001(app) groups=10001(app)
```

Alpine images use BusyBox, which has `addgroup` and `adduser` with other flags: `RUN addgroup -S -g 10001 app && adduser -S -D -H -u 10001 -G app app` (`-S` creates a system account, `-D` skips the password, `-H` skips the home directory). Many official images already include a user: `node` images have `node` (UID 1000), and `postgres` switches to `postgres` on its own.

You can also pick the user at run time with `--user UID:GID` (or `user: "10001:10001"` in Compose). The user does not need to exist in the image:

```bash
docker run --rm --user 10001:10001 alpine:3.25 id
docker run --rm --user 10001:10001 alpine:3.25 touch /etc/test
```

```text
uid=10001 gid=10001 groups=10001
touch: /etc/test: Permission denied
```

Some images expect root. The standard `nginx` image fails with `mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)` when you change its user. For such images, look for a non-root variant (for example `nginxinc/nginx-unprivileged`) or a Hardened Image. Ports below 1024 are not a problem: Docker lets non-root processes in a container bind to port 80.

## The docker group and rootless mode

Anyone who can run `docker` commands controls the host. The Docker daemon runs as root, so a member of the `docker` group can mount the host's `/` into a container and read or change any file:

```bash
docker run --rm -v /:/host alpine:3.25 head -1 /host/etc/shadow
```

```text
root:*::0:::::
```

Treat the `docker` group like `sudo` access. **Rootless mode** runs the daemon and containers as a normal user, so even a full escape lands in an account without root rights. On Linux, install the `docker-ce-rootless-extras` package and run `dockerd-rootless-setuptool.sh install` as your normal user. Some features are limited, for example binding host ports below 1024 needs extra setup. The [rootless mode docs](https://docs.docker.com/engine/security/rootless/) list the steps and limits.

## Give the container fewer privileges

### Drop Linux capabilities

Linux splits root's power into capabilities, such as `CHOWN` (change file owners) or `NET_BIND_SERVICE` (bind low ports). Docker gives containers a default set of 14. Most apps need none of them. Drop them all with `--cap-drop ALL` and add back only what fails:

```bash
docker run --rm --cap-drop ALL alpine:3.25 chown nobody /tmp
docker run --rm --cap-drop ALL --cap-add CHOWN alpine:3.25 chown nobody /tmp && echo "chown worked"
```

```text
chown: /tmp: Operation not permitted
chown worked
```

### Block privilege escalation and writes

`--security-opt no-new-privileges` stops a process from gaining more rights later, for example through a `setuid` program like `su` or `sudo`. Normal apps never need that, so it is safe to turn on.

An attacker who cannot write files cannot drop tools or change your code. `--read-only` makes the container's filesystem read-only. Give the app a `tmpfs` (a folder in memory) where it needs to write:

```bash
docker run --rm --read-only alpine:3.25 touch /hello
docker run --rm --read-only --tmpfs /tmp alpine:3.25 sh -c "touch /tmp/hello && ls /tmp"
```

```text
touch: /hello: Read-only file system
hello
```

### Put it together

Here is a web server with all of these settings, plus the memory and process limits from the "Working with Containers" chapter, which stop one container from using all of the host's resources:

```bash
docker run -d --name hardened \
  --user 10001:10001 --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges \
  --memory 256m --pids-limit 100 \
  -p 8000:8000 python:3.15-slim python -m http.server 8000
docker inspect --format '{{.HostConfig.ReadonlyRootfs}} {{.HostConfig.CapDrop}} {{.HostConfig.SecurityOpt}}' hardened
```

```text
true [ALL] [no-new-privileges]
```

The same settings in a `compose.yaml` service:

```yaml
services:
  web:
    image: python:3.15-slim
    command: python -m http.server 8000
    user: "10001:10001"
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    ports: ["8000:8000"]
```

### Avoid --privileged and the Docker socket

Two options remove almost all isolation, so use them only when you know exactly why:

- `--privileged` gives the container all capabilities and access to the host's devices. In a test, a normal container had 14 entries in `/dev` and a privileged one had 54.
- `-v /var/run/docker.sock:/var/run/docker.sock` gives the container full control of the Docker daemon, which is the same as root on the host (see the `docker` group above).

## Keep secrets out of images and environment variables

Never put passwords or API keys in a Dockerfile, with `ENV`, `ARG` or `COPY`. They stay in the image layers and anyone who pulls the image can read them. Environment variables at run time are better, but they still leak, for example to anyone who can run `docker inspect`:

```bash
docker run -d --name leaky -e DB_PASSWORD=s3cret alpine:3.25 sleep 300
docker inspect --format '{{.Config.Env}}' leaky
```

```text
[DB_PASSWORD=s3cret PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin]
```

Compose secrets mount the value as a file under `/run/secrets/` instead. Many official images, such as `postgres` and `mysql`, read a `_FILE` variable for this. Save this as `compose.yaml` next to a `db_password.txt` file:

```yaml
services:
  db:
    image: postgres:19
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./db_password.txt
```

```bash
docker compose up -d
docker compose exec db cat /run/secrets/db_password
```

```text
s3cret-from-file
```

The password is not in the environment or in `docker inspect`. Add `db_password.txt` to `.gitignore` so it never ends up in Git. When a build needs a secret, for example a token for a private package registry, use build secrets (`RUN --mount=type=secret`), covered in the "Building Images with BuildKit and Buildx" chapter.

## Scan images for vulnerabilities

A scanner compares the packages in an image with a database of known vulnerabilities (CVEs). The old `docker scan` command no longer exists. **Docker Scout** is Docker's scanner. It comes with Docker Desktop and needs a Docker account; `docker scout quickview` and `docker scout cves IMAGE` show the problems and the fixed versions (see the [Docker Scout docs](https://docs.docker.com/scout/)). **Trivy** is an open-source scanner that runs as a container, without an account. This scan shows only HIGH and CRITICAL problems, and `--ignore-unfixed` hides the ones that have no fix yet, because you cannot act on those:

```bash
docker run --rm -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image -q \
  --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed python:3.15-slim
```

```text
Report Summary
...
│ python:3.15-slim (debian 13.8)                                       │   debian   │        7        │
...
python:3.15-slim (debian 13.8)
==============================
Total: 7 (HIGH: 7, CRITICAL: 0)
...
```

Below the summary, Trivy lists each CVE with the installed and the fixed version. Without `--ignore-unfixed`, the same image showed 54 HIGH problems, most with no fix available. Most findings go away when you rebuild with `--pull` on a fresh base image or switch to a smaller one. To scan an image you built locally, also mount the Docker socket (`-v /var/run/docker.sock:/var/run/docker.sock`) so Trivy can read it. The "Docker in CI/CD" chapter runs a scan in CI.

## Sign images

Docker Content Trust (`DOCKER_CONTENT_TRUST`) and its Notary service are retired, so do not use them. The common tool today is [Cosign](https://docs.sigstore.dev/cosign/signing/signing_with_containers/) from the Sigstore project. Sign by digest so the signature belongs to one exact image:

```bash
cosign sign registry.example.com/alex/myapp@sha256:<digest>
cosign verify registry.example.com/alex/myapp@sha256:<digest> \
  --certificate-identity alex@example.com --certificate-oidc-issuer https://github.com/login/oauth
```

Without a key, Cosign signs with your identity from an OpenID login (here GitHub), and `verify` checks that this identity signed the image.

## AppArmor, SELinux and seccomp

Docker also uses Linux security modules that limit what a container can do, even as root. **seccomp** blocks dangerous system calls, and Docker applies a default profile to every container. **AppArmor** (Ubuntu, Debian) and **SELinux** (Fedora, RHEL) limit file and process access, and Docker uses them when the host has them turned on. `docker info --format '{{.SecurityOptions}}'` shows which ones your daemon uses, for example `[name=seccomp,profile=builtin name=cgroupns]`; on Ubuntu the list also has `name=apparmor`. Keep the defaults on and do not use `--security-opt seccomp=unconfined` unless a tool's docs require it.

To sum up: update often, start from trusted images, run as non-root with fewer privileges, pass secrets as files, and scan what you ship. The [Docker security docs](https://docs.docker.com/engine/security/) go further into each topic. The next chapter shows how to build images faster and safer with BuildKit and Buildx.
