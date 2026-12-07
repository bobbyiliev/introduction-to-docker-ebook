# Installing Docker

This chapter shows how to install Docker Engine on Linux and Docker Desktop on macOS, Windows and Linux, and how to check that the installation works.

## Which one to install

- On a **Linux server** or a Linux machine without a desktop, install **Docker Engine** from Docker's package repository.
- On **macOS or Windows**, install **Docker Desktop**. It is the supported way to run Docker there.
- On a **Linux desktop**, you can use either. Docker Engine is lighter. Docker Desktop gives you the same dashboard and tools as on macOS and Windows.

Install packages from Docker's own repository, not the `docker.io` or `podman-docker` packages from your distribution. Those are often older and can conflict with the official ones.

## Docker Engine on Ubuntu and Debian

Docker supports the 64-bit versions of Ubuntu 26.04 LTS, 24.04 LTS and 22.04 LTS (plus the latest interim release) and current Debian releases. The steps below were tested on Ubuntu 26.04.

First remove any conflicting packages. `apt` may report that none of them are installed, which is fine:

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

Then add Docker's signing key and repository:

```bash
# Add Docker's official GPG key
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to apt sources
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
```

The `tee` command prints the file it wrote. On Ubuntu 26.04 the `Suites` line becomes `resolute`, and `Architectures` shows `amd64` or `arm64`. The key is stored in its own file and the repository is limited to that key with `Signed-By`. Older guides use the `apt-key` command. It no longer exists in Ubuntu 26.04 or Debian 13, so skip any guide that still shows it.

On **Debian**, use the same commands but replace `ubuntu` with `debian` in both URLs, and use `$VERSION_CODENAME` on the `Suites` line.

Now install Docker Engine, the CLI, containerd and the Buildx and Compose plugins:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Check the versions:

```bash
docker --version
docker compose version
```

```text
Docker version 29.10.1, build c48360f
Docker Compose version v5.8.1
```

On a normal Ubuntu or Debian system the package starts the `docker` service right away and enables it on boot. Check it with `sudo systemctl status docker`, and start it with `sudo systemctl start docker` if it is not running.

## Docker Engine on Fedora and RHEL

Fedora and Red Hat Enterprise Linux use `dnf`. On **Fedora**, add the repository and install the packages:

```bash
sudo dnf config-manager addrepo --from-repofile https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

When `dnf` asks you to accept the GPG key, check that the fingerprint is `060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35`.

On **RHEL 8, 9 and 10**, the repository command is a little different:

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

On Fedora and RHEL the service does not start by itself. Start it and enable it on boot:

```bash
sudo systemctl enable --now docker
```

For other distributions, see the list at [docs.docker.com/engine/install](https://docs.docker.com/engine/install/).

## The convenience script (test machines only)

Docker also provides a script at `get.docker.com` that detects your distribution, adds the repository and installs everything in one step. It is useful for throwaway VMs and test machines. Use `--dry-run` first to see what it will do:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh --dry-run
```

```text
# Executing docker install script, commit: 8ad27bd3ac871feabe62f1d926c4067800c1732f
apt-get -qq update >/dev/null
DEBIAN_FRONTEND=noninteractive apt-get -y -qq install ca-certificates curl >/dev/null
install -m 0755 -d /etc/apt/keyrings
curl -fsSL "https://download.docker.com/linux/ubuntu/gpg" -o /etc/apt/keyrings/docker.asc
...
DEBIAN_FRONTEND=noninteractive apt-get -y -qq install docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-ce-rootless-extras docker-buildx-plugin docker-model-plugin >/dev/null
systemctl enable --now docker.service 2>/dev/null
```

Then run it without `--dry-run`:

```bash
sudo sh get-docker.sh
```

>{notice} Do not use the convenience script on production servers. It runs as root, installs the latest version without asking, does not let you pin versions, and is not designed to upgrade an existing installation. Always read a script from the internet before you run it.

## Check the installation

Run the `hello-world` image. Docker downloads it, starts a container and prints a message:

```bash
sudo docker run hello-world
```

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
58dee6a49ef1: Pulling fs layer
58dee6a49ef1: Download complete
58dee6a49ef1: Pull complete
c3bdf82c34d1: Download complete
Digest: sha256:1e4c05b897a751332ce85c7e9449da2d93514ea2dea6dbb0e2753c9e949b2bfa
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

## Run Docker without sudo

The Docker daemon listens on the Unix socket `/var/run/docker.sock`, which only `root` and members of the `docker` group can use. A normal user gets this error:

```bash
docker ps
```

```text
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

The packages create the `docker` group for you. Add your user to it:

```bash
sudo usermod -aG docker $USER
```

Log out and back in (or run `newgrp docker` in the current shell) so the new group takes effect. After that, `docker run hello-world` works without `sudo`.

>{notice} Membership in the `docker` group is the same as root access. Anyone in the group can start a container that mounts the host's file system and read or change any file on it.

For example, a normal user in the `docker` group can read `/etc/shadow`, which holds the password hashes and is readable only by root:

```bash
docker run --rm -v /etc:/host-etc alpine:3 head -2 /host-etc/shadow
```

```text
root:*:20780:0:99999:7:::
daemon:*:20780:0:99999:7:::
```

Only add users you would also trust with `sudo`. If you need to run Docker without root rights, use rootless mode, which the Security chapter explains.

## Docker Desktop

Docker Desktop installs everything in one package: Docker Engine (in a small Linux VM), the CLI, Compose, Buildx, a single-node Kubernetes cluster, Docker Scout, and Docker's AI tools such as Docker Model Runner, the MCP Toolkit and the Gordon assistant. It also has a dashboard to see your containers, images and volumes.

Download it from the install pages on docs.docker.com, run the installer and start the app. The `docker` command then works in your terminal.

- **macOS** ([install guide](https://docs.docker.com/desktop/setup/install/mac-install/)): the current or one of the two previous major macOS versions, on Apple silicon or Intel, with at least 4 GB of RAM. Open the `.dmg` file and drag Docker to Applications.
- **Windows** ([install guide](https://docs.docker.com/desktop/setup/install/windows-install/)): 64-bit Windows 10 22H2 or Windows 11 23H2 or later, with hardware virtualization turned on in the BIOS or UEFI and 8 GB of RAM. Docker Desktop uses the WSL 2 backend by default, so install WSL 2 first (`wsl --install` in an administrator terminal). Your containers then run in a Linux VM managed by WSL.
- **Linux** ([install guide](https://docs.docker.com/desktop/setup/install/linux/)): a 64-bit Ubuntu, Debian, Fedora or RHEL with KVM virtualization support, systemd, a GNOME, KDE or MATE desktop and at least 4 GB of RAM. Docker Desktop runs its own VM, separate from any Docker Engine you installed before.

**Licensing**: Docker Desktop is free for personal use, education, non-commercial open source projects and small businesses (fewer than 250 employees and less than 10 million US dollars in yearly revenue). Larger companies and government entities need a paid subscription (Pro, Team or Business). Docker Engine on Linux stays free and open source. Terms can change, so check the current [Docker Desktop license agreement](https://docs.docker.com/subscription/desktop-license/) before you use Desktop at work.

## Updating Docker

- **Docker Engine**: update it with your package manager, together with the rest of the system. For example `sudo apt update && sudo apt upgrade` on Ubuntu or `sudo dnf upgrade` on Fedora.
- **Docker Desktop**: it checks for updates and shows a notice in the Docker menu and the dashboard. You can control this in **Settings > Software updates**.

Running containers stop while the engine restarts during an update. Read the [release notes](https://docs.docker.com/engine/release-notes/) before you update a server.

## Uninstalling Docker

On Ubuntu and Debian, remove the packages:

```bash
sudo apt purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras
```

This keeps your images, containers and volumes. To delete them too, remove the data directories. This cannot be undone:

```bash
sudo rm -rf /var/lib/docker /var/lib/containerd
```

On Fedora and RHEL, use `sudo dnf remove` with the same package names. To remove Docker Desktop, open the dashboard, select the **Troubleshoot** icon in the top-right corner and then **Uninstall**. See the [Docker Desktop uninstall guide](https://docs.docker.com/desktop/uninstall/) for the files it leaves behind.

With Docker installed and `hello-world` working, you are ready to run real containers in the next chapter.
