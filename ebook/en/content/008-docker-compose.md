# Docker Compose

A real application often needs several containers: a web app, a database, a cache, maybe a proxy in front. Starting each one with a long `docker run` command is slow and easy to get wrong. Docker Compose describes all of them in one file, `compose.yaml`, and starts them with one command. Compose is part of Docker as `docker compose`. The old `docker-compose` program with a dash is gone.

## The example application

This chapter uses one small project from start to end. Requests go through an nginx proxy (`proxy`) to a Python web app (`web`), which counts visits in Redis (`redis`) and asks PostgreSQL (`db`) for its version.

Create a folder called `myapp`. Save the app as `app.py`:

```python
import os
import socket
import psycopg
import redis
from flask import Flask

app = Flask(__name__)
cache = redis.Redis(host="redis", port=6379)

@app.get("/")
def index():
    visits = cache.incr("visits")
    with psycopg.connect(os.environ["DATABASE_URL"]) as conn:
        version = conn.execute("SHOW server_version").fetchone()[0]
    return f"Hello from {socket.gethostname()}. Visit {visits}. PostgreSQL {version}.\n"
```

Save its dependencies as `requirements.txt`:

```text
flask==3.1.3
psycopg[binary]==3.3.9
redis==8.2.0
```

Save this as `Dockerfile`. It uses the Flask development server, which is fine for this chapter:

```dockerfile
FROM python:3.15-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
```

Save the proxy configuration as `proxy/default.conf`:

```nginx
server {
    listen 80;
    location / { proxy_pass http://web:8000; }
}
```

Save the database password as `.env`. Keep this file out of the image and out of Git by adding the line `.env` to both `.dockerignore` and `.gitignore`:

```ini
POSTGRES_PASSWORD=change-me
```

## The compose.yaml file

Save this as `compose.yaml`:

```yaml
services:
  proxy:
    image: nginx:1.30-alpine
    ports:
      - "8080:80"
    volumes:
      - ./proxy/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on: [web]

  web:
    build: .
    init: true
    environment:
      DATABASE_URL: postgresql://postgres:${POSTGRES_PASSWORD}@db:5432/postgres
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    develop:
      watch:
        - action: sync+restart
          path: ./app.py
          target: /app/app.py
        - action: rebuild
          path: ./requirements.txt

  db:
    image: postgres:19
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s

  redis:
    image: redis:8
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  adminer:
    image: adminer:5
    profiles: [tools]
    ports:
      - "127.0.0.1:8081:8080"

volumes:
  pgdata:
```

The file has no `version:` line. Compose ignores that key, and guides that still use it are out of date. The rest means:

- **`services`**: each entry becomes one or more containers. The service name is also the host name other services use to reach it.
- **`image` or `build`**: `proxy`, `db` and `redis` use ready-made images. `web` has `build: .`, so Compose builds it from the `Dockerfile` in this folder.
- **`ports`**: works like `-p`. Only `proxy` publishes a port. The other services are reachable only inside the project.
- **`environment`**: sets variables in the container. Compose fills in `${POSTGRES_PASSWORD}` from `.env`. To pass a whole file to a container, use `env_file: .env`.
- **`init: true`**: runs a small init process, so the app stops at once instead of after a 10 second timeout.
- **`volumes`**: the top-level section declares the named volume `pgdata` (created as `myapp_pgdata`) and `db` mounts it. `proxy` bind mounts its config file read-only.

Compose also creates a network for the project, `myapp_default`, and attaches every service to it. That is why `app.py` reaches `redis` and the proxy reaches `web` by name, as in the networking chapter. You can declare your own networks under a top-level `networks:` key, for example to keep the proxy away from the database.

`depends_on` sets the start order. With a plain list, as in `proxy`, Compose only waits until `web` has started. A started database may not accept connections yet, so `web` uses `condition: service_healthy`: Compose waits until the `healthcheck` of `db` and `redis` passes (`pg_isready` and `redis-cli ping`) before it starts `web`.

## Running the application

Start everything in the background from the `myapp` folder:

```bash
docker compose up -d
```

```text
...
[+] up 7/7
 ✔ Image myapp-web         Built                                            4.9s
 ✔ Network myapp_default   Created                                          0.0s
 ✔ Volume myapp_pgdata     Created                                          0.0s
 ✔ Container myapp-redis-1 Healthy                                          6.3s
 ✔ Container myapp-db-1    Healthy                                          6.2s
 ✔ Container myapp-web-1   Started                                          6.2s
 ✔ Container myapp-proxy-1 Started                                          6.0s
```

Compose built the `web` image, created the network and the volume, waited for `db` and `redis` to be healthy, and then started `web` and `proxy`. The project name `myapp` comes from the folder name. Without `-d`, Compose stays in the foreground and prints the logs until you press `Ctrl+C`.

```bash
docker compose ps
```

```text
NAME            IMAGE               COMMAND                  SERVICE   CREATED         STATUS                   PORTS
myapp-db-1      postgres:19         "docker-entrypoint.s…"   db        7 seconds ago   Up 6 seconds (healthy)   5432/tcp
myapp-proxy-1   nginx:1.30-alpine   "/docker-entrypoint.…"   proxy     6 seconds ago   Up Less than a second    0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
myapp-redis-1   redis:8             "docker-entrypoint.s…"   redis     7 seconds ago   Up 5 seconds (healthy)   6379/tcp
myapp-web-1     myapp-web           "flask --app app run…"   web       6 seconds ago   Up Less than a second    8000/tcp
```

```bash
curl http://localhost:8080
```

```text
Hello from 50f03075c77b. Visit 1. PostgreSQL 19.0 (Debian 19.0-2.pgdg13+1).
```

A `502 Bad Gateway` in the first second means Flask is not listening yet. Try again.

`docker compose logs` shows the output of all services. `docker compose logs -f web` follows the log of one service, with each line marked by the container name, such as `web-1  |`. `docker compose exec` runs a command in a running service:

```bash
docker compose exec redis redis-cli get visits
```

```text
2
```

`docker compose config` prints the final configuration with the values from `.env` filled in, such as `DATABASE_URL: postgresql://postgres:change-me@db:5432/postgres`. Use it when a setting does not end up where you expect.

## Developing with docker compose watch

The `develop.watch` block of `web` tells Compose what to do when files change. `sync+restart` copies `app.py` into the running container and restarts it. `rebuild` builds a new image and replaces the container when `requirements.txt` changes. `sync` only copies files, for apps that reload code on their own. Start watching in a second terminal:

```bash
docker compose watch
```

Change `Hello from` to `Hi from` in `app.py` and save. Compose reacts:

```text
...
Watch enabled
Syncing service "web" after 1 changes were detected
 Container myapp-web-1 Restarting
 Container myapp-web-1 Started
service(s) ["web"] restarted
```

The next request answers with `Hi from`. Press `Ctrl+C` to stop watching.

## Profiles

A service with `profiles` only starts when you turn on its profile. The `adminer` service, a small web tool for the database, belongs to the `tools` profile. A plain `docker compose up -d` skips it. This command starts it too, on `http://127.0.0.1:8081`:

```bash
docker compose --profile tools up -d
```

Use profiles for debug tools, test runners and other services you need only sometimes. Stop them with `docker compose --profile tools down`, because a plain `down` leaves them running.

## Scaling a service

`--scale` runs several containers of one service. This works for `web` because it does not publish a host port. Only one container can own port 8080, which is one reason to put a proxy in front:

```bash
docker compose up -d --scale web=3
docker compose restart proxy
```

`docker compose ps` now lists `myapp-web-1`, `myapp-web-2` and `myapp-web-3`. The name `web` resolves to three addresses, and nginx spreads requests over them. nginx looks up the name only when it starts, so restart the proxy after scaling. The host name in the response shows which container answered. Compose scaling stays on one machine. For more, see the Swarm and Kubernetes chapters.

## Updating and stopping

`docker compose pull` downloads newer versions of the images, and `docker compose build` rebuilds the services that have a `build` section. Run `docker compose up -d` afterwards, and Compose replaces only the containers whose image or configuration changed.

`docker compose down` stops and removes the containers and the `myapp_default` network. The `myapp_pgdata` volume stays, so the database keeps its data for the next `up`. `docker compose down -v` also removes the named volumes of the project. Use it when you want a clean start, and never on a database whose data you need.

The [Compose file reference](https://docs.docker.com/reference/compose-file/) lists every key, and the [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) page covers the watch actions in detail. The next chapter looks at how to keep your containers secure.
