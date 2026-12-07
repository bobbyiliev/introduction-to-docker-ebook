# Docker Swarm

Swarm mode turns several Docker hosts into one cluster. It is built into Docker Engine, so there is nothing extra to install, and it uses the same images and almost the same Compose files you already know.

## When Swarm is a good fit

A swarm is a group of machines running Docker that are joined into a cluster. Each machine is a **node**. There are two kinds:

- **Manager nodes** keep the state of the cluster and decide where containers run. For high availability, run 3 or 5 managers (an odd number, so they can always agree on a leader).
- **Worker nodes** run the containers the managers give them. By default, managers also run containers.

In 2026 Swarm is still part of Docker Engine and still maintained. It is a good fit for small clusters of a few servers, for teams that already use Compose, and for setups where Kubernetes would be more work than the app needs. Kubernetes has a much larger ecosystem, managed cloud offerings and more features. Choose it when you need those, or when your company already runs it.

## Create the swarm

The examples use three Docker hosts on one network: `manager1` (192.0.2.2), `worker1` (192.0.2.3) and `worker2` (192.0.2.4). The same steps work on cloud servers, for example three DigitalOcean Droplets with Docker installed. The nodes must reach each other on TCP port 2377, TCP and UDP port 7946, and UDP port 4789.

On `manager1`, start a new swarm. `--advertise-addr` is the IP address the other nodes use to reach this manager:

```bash
docker swarm init --advertise-addr 192.0.2.2
```

```text
Swarm initialized: current node (vt1cyotqpfa9ai1rabbwhol8k) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-0xyoau5o79v5fftr1eymwdzwmgjietltlxpqrj6mc546ne5rtu-efk4zv18fkf6idhy2cci347ny 192.0.2.2:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

The token works like a password for the cluster: anyone who has it can join. There is one token for workers and another for managers. Print them again at any time on a manager with `docker swarm join-token worker` or `docker swarm join-token manager`.

Run the join command on `worker1` and `worker2`:

```bash
docker swarm join --token SWMTKN-1-0xyoau5o79v5fftr1eymwdzwmgjietltlxpqrj6mc546ne5rtu-efk4zv18fkf6idhy2cci347ny 192.0.2.2:2377
```

```text
This node joined a swarm as a worker.
```

Back on the manager, list the nodes. This command works only on a manager:

```bash
docker node ls
```

```text
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
vt1cyotqpfa9ai1rabbwhol8k *   manager1   Ready     Active         Leader           29.10.1
uck6svx337ganh1nmr3xh8l6p     worker1    Ready     Active                          29.10.1
t0uhiwfq3k18l5za2irlpd3ka     worker2    Ready     Active                          29.10.1
```

The `*` marks the node you are on. To turn a worker into a manager, or back, run `docker node promote worker1` or `docker node demote worker1` on a manager.

## Services

In a swarm you create a **service** instead of running containers with `docker run`. A service describes the image, the number of copies (replicas) and the ports. The managers start the containers, called **tasks**, on the nodes and keep the number of replicas you asked for.

```bash
docker service create --name web --replicas 3 -p 8080:80 nginx:1.29-alpine
```

```text
ag3aonode5layqsbj79e4j2eb
overall progress: 3 out of 3 tasks
...
verify: Service ag3aonode5layqsbj79e4j2eb converged
```

`docker service ls` lists the services. `docker service ps` lists the tasks of one service and the node each task runs on:

```bash
docker service ps web
```

```text
ID             NAME      IMAGE               NODE       DESIRED STATE   CURRENT STATE           ERROR     PORTS
784cet03iio3   web.1     nginx:1.29-alpine   worker1    Running         Running 5 seconds ago
ammsei1oq4ia   web.2     nginx:1.29-alpine   worker2    Running         Running 5 seconds ago
6lbz94apv5on   web.3     nginx:1.29-alpine   manager1   Running         Running 5 seconds ago
```

The published port works on every node, even on a node that runs no task for the service: Swarm's routing mesh sends the request to a running task. In front of a real cluster you put a load balancer that points at all the nodes.

Change the number of replicas with `scale`:

```bash
docker service scale web=5
```

```text
web scaled to 5
overall progress: 5 out of 5 tasks
...
verify: Service web converged
```

## Rolling updates

To deploy a new image, update the service. `--update-parallelism 1` replaces one task at a time and `--update-delay 10s` waits 10 seconds between tasks, so most of the replicas keep serving traffic:

```bash
docker service update --image nginx:1.30-alpine --update-parallelism 1 --update-delay 10s web
```

While the update runs, check the tasks from a second terminal:

```bash
docker service ps web
```

```text
ID             NAME        IMAGE               NODE       DESIRED STATE   CURRENT STATE             ERROR     PORTS
784cet03iio3   web.1       nginx:1.29-alpine   worker1    Running         Running 45 seconds ago
ammsei1oq4ia   web.2       nginx:1.29-alpine   worker2    Running         Running 45 seconds ago
y0giw9ujqq9j   web.3       nginx:1.30-alpine   worker2    Running         Running 7 seconds ago
6lbz94apv5on    \_ web.3   nginx:1.29-alpine   manager1   Shutdown        Shutdown 7 seconds ago
gpet7hahfjej   web.4       nginx:1.30-alpine   manager1   Running         Running 21 seconds ago
pdoxjzz9x4jp    \_ web.4   nginx:1.29-alpine   manager1   Shutdown        Shutdown 21 seconds ago
7xhn0lcqokx6   web.5       nginx:1.29-alpine   worker1    Running         Running 34 seconds ago
```

Two tasks already run 1.30 and three still run 1.29. If an update goes wrong, `docker service rollback web` goes back to the previous version.

## When a node fails or needs maintenance

When a node goes down, the managers start its tasks on the other nodes. Here `worker1` was switched off, and its two tasks moved to `worker2`:

```bash
docker service ps web --filter desired-state=running
```

```text
ID             NAME      IMAGE               NODE       DESIRED STATE   CURRENT STATE                ERROR     PORTS
ugvnsvaot7ng   web.1     nginx:1.30-alpine   manager1   Running         Running about a minute ago
e0sdmhnw9inh   web.2     nginx:1.30-alpine   worker2    Running         Running 5 seconds ago
l802slrqvp8h   web.3     nginx:1.30-alpine   manager1   Running         Running 28 seconds ago
gpet7hahfjej   web.4     nginx:1.30-alpine   manager1   Running         Running about a minute ago
pp6tqneftv1g   web.5     nginx:1.30-alpine   worker2    Running         Running 5 seconds ago
```

For planned work on a node, such as OS updates, **drain** it first. Swarm moves its tasks to other nodes and starts no new ones there. Set it back to `active` when you are done:

```bash
docker node update --availability drain worker2
docker node update --availability active worker2
```

A node that comes back gets no running tasks moved back to it, only new ones from scaling or updates. Remove a service with `docker service rm web`.

## Stacks: Compose files on a swarm

A **stack** is a group of services from a Compose file. The `deploy:` section sets the replicas, placement and update settings (`update_config`).

Swarm has its own secrets, stored encrypted on the managers and mounted as files in `/run/secrets/` inside the containers. Create one from standard input:

```bash
printf "change-me" | docker secret create db_password -
```

Save this as `compose.yaml`:

```yaml
services:
  web:
    image: nginx:1.30-alpine
    ports:
      - "8080:80"
    deploy:
      replicas: 3
      placement:
        constraints:
          - node.role == worker

  db:
    image: postgres:19
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - db-data:/var/lib/postgresql
    deploy:
      placement:
        constraints:
          - node.hostname == manager1

volumes:
  db-data:

secrets:
  db_password:
    external: true
```

The web replicas run only on workers. Volumes are local to each node, so the database is pinned to one node where its data lives. `external: true` means the secret already exists in the swarm. Deploy the stack and check it:

```bash
docker stack deploy -c compose.yaml shop
docker stack services shop
```

```text
Since --detach=false was not specified, tasks will be created in the background.
In a future release, --detach=false will become the default.
Creating network shop_default
Creating service shop_web
Creating service shop_db
ID             NAME       MODE         REPLICAS   IMAGE               PORTS
lhz8v06up6l5   shop_db    replicated   1/1        postgres:19
tl9nl7esnc3j   shop_web   replicated   3/3        nginx:1.30-alpine   *:8080->80/tcp
```

To change the stack, edit the file and run the same `docker stack deploy` command again. `docker stack ps shop` shows the tasks, `docker stack ls` lists the stacks and `docker stack rm shop` removes one.

## Leave the swarm

Run `docker swarm leave` on a worker. After the manager shows the node as `Down`, remove it from the list with `docker node rm worker2`. A manager must use `--force` to leave. On the last manager this deletes the swarm and all its services:

```bash
docker swarm leave --force
```

```text
Node left the swarm.
```

## Check your knowledge

- Why should a swarm have 3 or 5 managers, and not 2 or 4?
- What happens to the tasks on a node when you drain it?
- Why is the database in the stack pinned to one node?

The [Swarm mode documentation](https://docs.docker.com/engine/swarm/) covers the rest, including overlay networks and locking the swarm. The next chapter looks at how Docker runs AI models and tools.
