# Docker in CI/CD

CI/CD (continuous integration and continuous delivery) means a server builds, tests and publishes your code on every change, instead of you doing it by hand. Docker fits this well: the CI server builds the same image you build on your laptop, runs the tests inside it, and pushes it to a registry. This chapter builds a complete pipeline with GitHub Actions.

The pipeline in this chapter does the same thing on every change, and pushes only from the `main` branch:

```text
pull request:   build -> test -> scan
push to main:   build -> test -> scan -> push to ghcr.io
```

Testing before pushing means a broken image never reaches the registry. The registry here is the GitHub Container Registry (`ghcr.io`), because every GitHub repository can push to it without a separate account or password.

## The example app

The app is a tiny Python web server with one test. Save this as `app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

def greeting(name):
    return f"Hello, {name}"

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(greeting("Docker").encode())

if __name__ == "__main__":
    HTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

Save the test as `test_app.py`:

```python
import unittest
from app import greeting

class GreetingTest(unittest.TestCase):
    def test_greeting(self):
        self.assertEqual(greeting("CI"), "Hello, CI")
```

And the `Dockerfile`:

```dockerfile
FROM python:3.15-slim
WORKDIR /app
COPY app.py test_app.py ./
USER 10001
EXPOSE 8000
CMD ["python", "app.py"]
```

## Run the steps on your machine first

A CI job only runs commands, so try the same commands locally before you write the workflow. Build the image and run the tests inside it:

```bash
docker build -t myapp:test .
docker run --rm myapp:test python -m unittest -v
```

```text
test_greeting (test_app.GreetingTest.test_greeting) ... ok

----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
```

The exit code is what CI cares about: `0` when the tests pass, anything else fails the job. Next, scan the image with Trivy (see "Security"). `--exit-code 1` makes Trivy fail when it finds a CRITICAL problem that has a fix. The Docker socket is mounted so Trivy can read the local image:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 image -q \
  --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 myapp:test
echo $?
```

```text
...
│ myapp:test (debian 13.8)                                             │   debian   │        0        │
...
0
```

With `--severity HIGH,CRITICAL` the same scan exits with `1`, because the base image had HIGH problems that day. Pick the level your team can keep green, and rebuild often so fixes arrive.

## The GitHub Actions workflow

Save this as `.github/workflows/docker.yml` in your repository:

```yaml
name: docker

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: docker/setup-buildx-action@v4

      - name: Build test image
        uses: docker/build-push-action@v7
        with:
          context: .
          load: true
          tags: myapp:test
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Run tests
        run: docker run --rm myapp:test python -m unittest -v

      - name: Scan image
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 \
            image -q --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 myapp:test

      - name: Log in to GitHub Container Registry
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Image tags and labels
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=ref,event=branch
            type=sha

      - name: Push image
        if: github.event_name != 'pull_request'
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
```

Here is what each part does:

- `on` runs the workflow for pull requests and for pushes to `main`. The `if: github.event_name != 'pull_request'` lines skip the login and the push for pull requests, so only code merged into `main` reaches the registry.
- `permissions` gives the built-in `GITHUB_TOKEN` the right to write packages. GitHub creates this token for every run, so you do not store any password.
- `docker/setup-buildx-action` sets up a Buildx builder (see "Building Images with BuildKit and Buildx").
- `docker/build-push-action` builds the image. `load: true` puts it into the runner's local image store, so the next steps can run it with `docker run`.
- `cache-from: type=gha` and `cache-to: type=gha,mode=max` keep the build cache in the GitHub Actions cache. A fresh runner starts empty every time, so without this every build starts from zero. `mode=max` also caches the layers of earlier stages in multi-stage builds.
- `docker/metadata-action` creates the tags. A push to `main` with commit `1a2b3c4` gets `ghcr.io/alex/myapp:main` and `ghcr.io/alex/myapp:sha-1a2b3c4`. The sha tag tells you exactly which commit an image came from. Add `type=semver,pattern={{version}}` and a `tags: ['v*']` trigger to also publish release tags such as `1.4.0`.
- The second `build-push-action` step builds again with the same cache, so it takes seconds, and pushes the image.

The first push creates a private package on GitHub; you can make it public in the package settings. Pull it like any other image, for example `docker pull ghcr.io/alex/myapp:main`.

The version numbers after `@` are the current major versions in December 2026. Dependabot can open a pull request when a new version comes out. For third-party actions, consider pinning to a full commit SHA instead of a tag, because a tag can be moved to different code.

## Tests that need other services

When the tests need a database or another service, start everything with Compose (see "Docker Compose"), using a `compose.yaml` with a `web` service for the app. `--wait` waits until the services are running and healthy, so the tests do not start too early. Add steps like these to the job:

```yaml
      - name: Start services
        run: docker compose up -d --build --wait

      - name: Run tests
        run: docker compose exec -T web python -m unittest

      - name: Stop services
        if: always()
        run: docker compose down -v
```

`-T` turns off the terminal, which CI does not have. `if: always()` cleans up even when the tests fail. For `--wait` to be useful, give your services a `healthcheck` (chapters 005 and 008).

## Multi-platform images

To build for both Intel/AMD (`amd64`) and Arm (`arm64`) machines, add QEMU emulation before the Buildx step and a `platforms` line under `with:` in the "Push image" step:

```yaml
      - uses: docker/setup-qemu-action@v4

      - uses: docker/setup-buildx-action@v4
```

```yaml
          platforms: linux/amd64,linux/arm64
```

Emulation is slow for large builds. GitHub also offers Arm runners, which build the `arm64` image natively. Another option is a remote build service such as [Depot](https://depot.dev/docs/container-builds/overview), which builds each platform on a machine of that type and gives you one multi-platform image. The "Building Images with BuildKit and Buildx" chapter explains multi-platform builds and how to try them locally with `docker buildx build --platform linux/amd64,linux/arm64`.

## Other CI systems

GitLab CI, Jenkins, CircleCI and others run the same `docker build`, `docker run` and `docker push` commands. Only the way you log in and name the image changes. In GitLab CI, a job uses a Docker-in-Docker service (the runner must allow privileged mode) and the registry variables GitLab provides. Save this as `.gitlab-ci.yml`:

```yaml
build:
  image: docker:29
  services:
    - docker:29-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker run --rm "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" python -m unittest -v
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

Whatever the system, keep registry passwords in its secret store and pass them with `--password-stdin`, never in the file. See the Docker docs on [CI with GitHub Actions](https://docs.docker.com/build/ci/github-actions/) for more examples.

With a pipeline in place, every change produces a tested, scanned image with a clear tag. The next chapter shows where these images often run in production: Kubernetes.
