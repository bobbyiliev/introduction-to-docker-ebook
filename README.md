<p align="center"><img src="ebook/en/assets/cover.jpg" height="450" width="auto" alt="Introduction to Docker cover"></p>

<div align="center">
    <p>
        <a name="stars"><img src="https://img.shields.io/github/stars/bobbyiliev/introduction-to-docker-ebook?style=for-the-badge"></a>
        <a name="forks"><img src="https://img.shields.io/github/forks/bobbyiliev/introduction-to-docker-ebook?logoColor=green&style=for-the-badge"></a>
        <a name="contributions"><img src="https://img.shields.io/github/contributors/bobbyiliev/introduction-to-docker-ebook?logoColor=green&style=for-the-badge"></a>
        <a name="license"><img src="https://img.shields.io/github/license/bobbyiliev/introduction-to-docker-ebook?style=for-the-badge"></a>
    </p>
</div>

# Introduction to Docker

A free, open-source eBook that teaches you Docker. You will learn how to run containers, build your own images with a Dockerfile, connect containers with networks, keep data in volumes, and run whole applications with Docker Compose.

The book is for developers, system administrators, DevOps engineers and students who are new to containers. After the basics, it covers security, building images with BuildKit, troubleshooting, CI/CD, Kubernetes, Docker Swarm, and running AI models with Docker. Every command was run on Docker Engine 29 with Docker Compose v5, and the output in the book is real.

**If the book helps you, please give the repository a star.**

## Download

- **PDF**: [light theme](https://github.com/bobbyiliev/introduction-to-docker-ebook/raw/main/ebook/en/export/introduction-to-docker-light.pdf) or [dark theme](https://github.com/bobbyiliev/introduction-to-docker-ebook/raw/main/ebook/en/export/introduction-to-docker-dark.pdf)
- **EPUB** for e-readers: [introduction-to-docker.epub](https://github.com/bobbyiliev/introduction-to-docker-ebook/raw/main/ebook/en/export/introduction-to-docker.epub)
- **Website**: [docker.bobby.sh](https://docker.bobby.sh)

Released versions are on the [releases page](https://github.com/bobbyiliev/introduction-to-docker-ebook/releases).

## Chapters

- [About the book](ebook/en/content/000-introduction.md)
- [What is Docker](ebook/en/content/001-docker.md)
- [Installing Docker](ebook/en/content/002-installation.md)
- [Working with Containers](ebook/en/content/003-docker-containers.md)
- [Docker Images](ebook/en/content/004-docker-images.md)
- [Writing a Dockerfile](ebook/en/content/005-dockerfile.md)
- [Networking](ebook/en/content/006-docker-networking.md)
- [Volumes and Storage](ebook/en/content/007-docker-volumes.md)
- [Docker Compose](ebook/en/content/008-docker-compose.md)
- [Security](ebook/en/content/009-docker-security.md)
- [Building Images with BuildKit and Buildx](ebook/en/content/010-building-images.md)
- [Troubleshooting and Debugging](ebook/en/content/011-docker-debugging.md)
- [Docker in CI/CD](ebook/en/content/012-docker-ci-cd.md)
- [From Docker to Kubernetes](ebook/en/content/013-docker-and-kubernetes.md)
- [Docker Swarm](ebook/en/content/014-docker-swarm.md)
- [Docker and AI](ebook/en/content/015-docker-and-ai.md)
- [Wrap Up](ebook/en/content/999-conclusion.md)

## Sponsors

Thank you to the sponsors who support this book.

- **[DevOps Daily](https://devops-daily.com/)**: hands-on DevOps tutorials, interactive simulators, quizzes and exercises, and a weekly newsletter. A good next step after this book, with topics like Kubernetes, Terraform, Linux and CI/CD.
- **[Materialize](https://materialize.com/)**: a live data layer that you query with PostgreSQL-style SQL. It keeps the results of your views up to date as the data changes.
- **[DigitalOcean](https://m.do.co/c/2a9bba940f39)**: if you need a server to run Docker on, or a managed Kubernetes cluster, you can create one on DigitalOcean with this referral link.
- **[DevDojo](https://devdojo.com?ref=bobbyiliev)**: tutorials, courses and a community for web developers.

## Build the eBook

The eBook is built with [Ibis Next](https://github.com/Hi-Folks/ibis-next). You need PHP 8.2 or newer and Composer.

```bash
composer global require hi-folks/ibis-next
cd ebook/en
ibis-next pdf          # PDF, light theme
ibis-next pdf dark     # PDF, dark theme
ibis-next epub         # EPUB
```

The files are saved in `ebook/en/export/`.

Every merge to `main` rebuilds the files. A new release is created by running the "Build eBooks" workflow from the Actions tab.

## About the author

My name is Bobby Iliev, and I have been working as a Linux DevOps Engineer since 2014. I am a Linux lover and a supporter of open source, and I believe in sharing knowledge.

Visit my blog at [bobbyiliev.com](https://bobbyiliev.com), follow me on X [@bobbyiliev\_](https://x.com/bobbyiliev_), or [buy me a coffee](https://www.buymeacoffee.com/bobbyiliev).

## Other eBooks

- [101 Linux Commands](https://github.com/bobbyiliev/101-linux-commands)
- [Introduction to Bash Scripting](https://github.com/bobbyiliev/introduction-to-bash-scripting)
- [Introduction to Git and GitHub](https://github.com/bobbyiliev/introduction-to-git-and-github-ebook)
- [Introduction to SQL](https://github.com/bobbyiliev/introduction-to-sql)
- [Introduction to Kubernetes](https://github.com/bobbyiliev/introduction-to-kubernetes-ebook)
- [Introduction to Laravel Go](https://github.com/bobbyiliev/introduction-to-laravel-go-ebook)

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open a pull request.

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=bobbyiliev/introduction-to-docker-ebook&type=date&legend=top-left)](https://www.star-history.com/#bobbyiliev/introduction-to-docker-ebook&type=date&legend=top-left)

## License

[MIT](LICENSE)
