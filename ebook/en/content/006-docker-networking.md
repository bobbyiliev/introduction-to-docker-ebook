# Networking

Most applications are more than one container: a web app talks to a database, a worker talks to a queue. This chapter shows how containers find and reach each other, how you open them to the outside world, and how to find out why a connection fails.

## The networks Docker creates for you

A fresh Docker installation has three networks:

```bash
docker network ls
```

```text
NETWORK ID     NAME      DRIVER    SCOPE
c6bbf4dfbb17   bridge    bridge    local
9df805851b06   host      host      local
3ab62354d69c   none      null      local
```

Each network uses a driver. The driver decides how the network works:

- `bridge`: a private network on the host. Containers get their own IP address and reach the outside through the host. This is the default.
- `host`: the container uses the host's network directly, with no isolation.
- `none`: the container has no network at all, only a loopback interface.

## The default bridge and its limit

If you start a container without `--network`, Docker puts it on the network called `bridge`. Start two containers there and try to reach one from the other by name:

```bash
docker run -d --name web1 nginx:1.30-alpine
docker run -d --name web2 nginx:1.30-alpine
docker exec web2 ping -c 1 web1
```

```text
ping: bad address 'web1'
```

Containers on the default bridge can only reach each other by IP address, and those addresses change when containers are recreated. Docker keeps this behavior for backward compatibility. For anything you build yourself, use a user-defined network instead.

## User-defined bridge networks

A network that you create is also a bridge network, but Docker runs a small DNS server for it. Every container on the network can look up every other container by its name.

Create a network and look at it:

```bash
docker network create appnet
docker network inspect appnet
```

```text
2fc2d5d7ee431d4e67dde3df8bf4f765cc954fefb63d52b6bbeda6041eb574e9
[
    {
        "Name": "appnet",
        "Driver": "bridge",
        ...
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        ...
        "Containers": {},
        ...
```

Docker picked a free subnet for you. The `Containers` section is empty because nothing is connected yet.

### Example: an app that reaches its database by name

Start a PostgreSQL server on the network and name it `db`:

```bash
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=secret postgres:19
```

Now start a second container on the same network that connects to the host name `db`. Here the `psql` client plays the role of the app:

```bash
docker run --rm --network appnet -e PGPASSWORD=secret postgres:19 \
  psql -h db -U postgres -c "SELECT current_database(), inet_server_addr();"
```

```text
 current_database | inet_server_addr
------------------+------------------
 postgres         | 172.18.0.2
(1 row)
```

The app used the name `db`, and Docker's DNS server turned it into the address `172.18.0.2`. Your own application works the same way: put `db` as the database host in its settings, and it keeps working even when the database container gets a new IP address. The database does not need `-p`, because the app reaches it inside the network. Nothing outside the host can reach it.

### Connecting and disconnecting

A container can be on more than one network. Connect a running container with `docker network connect`:

```bash
docker run -d --name web nginx:1.30-alpine
docker network connect appnet web
docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{$v.IPAddress}}{{println}}{{end}}' web
```

```text
appnet 172.18.0.3
bridge 172.17.0.2
```

The container now has one address on each network, and other containers on `appnet` can reach it as `web`. `docker network disconnect appnet web` removes it from the network again.

`docker network rm appnet` removes a network, but only after you remove or disconnect its containers. `docker network prune` removes all networks that no container uses.

## Publishing ports

Containers on a bridge network are not reachable from outside the host. To open a port, publish it with `-p HOST_PORT:CONTAINER_PORT` (you saw this in the containers chapter). `docker port` shows what a container publishes:

```bash
docker run -d --name site -p 8080:80 nginx:1.30-alpine
docker port site
```

```text
80/tcp -> 0.0.0.0:8080
80/tcp -> [::]:8080
```

`0.0.0.0` and `[::]` mean every network interface of the host, so other machines on your network can open port 8080 too. For a database or an admin page that only you need, bind the port to `127.0.0.1`:

```bash
docker run -d --name web-local -p 127.0.0.1:8081:80 nginx:1.30-alpine
docker port web-local
```

```text
80/tcp -> 127.0.0.1:8081
```

>{notice} On Linux, published ports skip firewalls such as `ufw`, because Docker writes its own firewall rules. A port published on `0.0.0.0` is open to the network even if `ufw` blocks it. Bind to `127.0.0.1` when the port does not need to be public. The [packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/) page has the details.

## The host and none drivers

With `--network host`, the container shares the host's network. A server on port 80 in the container is on port 80 of the host, with no `-p` needed. Docker ignores `-p` in this mode and warns you:

```bash
docker run -d --name web-host --network host -p 8080:80 nginx:1.30-alpine
```

```text
WARNING: Published ports are discarded when using host network mode
1900dab6299b102cb7c040c4e7db0335dc3ffc626b59990a3f8cc927851f2066
```

Use host networking when a program needs many ports or the best network speed, and you accept that it has no network isolation. It works on Linux. Docker Desktop supports it from version 4.34: sign in to Docker Desktop, then turn on **Settings > Resources > Network > Enable host networking**.

With `--network none`, the container has only a loopback interface. Use it for jobs that must not touch the network:

```bash
docker run --rm --network none busybox:1.37 ip addr
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
    ...
```

## Overlay networks

An overlay network connects containers that run on different Docker hosts, as if they were on one network. It needs Docker Swarm mode: on a normal host, `docker network create --driver overlay` fails with `This node is not a swarm manager`. The Docker Swarm chapter sets up a swarm and uses overlay networks.

## Macvlan networks

A macvlan network gives each container its own MAC address and an IP address on your physical network, so it looks like a separate machine on the LAN. Some older applications and network tools need this. You tell Docker which host interface to use with `parent`, and the subnet and gateway of your real network:

```bash
docker network create -d macvlan --subnet 192.0.2.0/24 --gateway 192.0.2.1 -o parent=eth0 lan
docker run --rm --network lan --ip 192.0.2.50 busybox:1.37 ip -4 addr show eth0
```

```text
39: eth0@if2: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue
    inet 192.0.2.50/24 brd 192.0.2.255 scope global eth0
```

 Macvlan only works on Linux hosts, and many Wi-Fi drivers and cloud networks block it. Most applications do not need it.

## Troubleshooting with a throwaway container

When one container cannot reach another, start a temporary container on the same network and test from there. The app image often lacks network tools, and a throwaway container leaves nothing behind thanks to `--rm`.

The small `busybox` image has `nslookup` and `wget`. First check that the name resolves:

```bash
docker run --rm --network appnet busybox:1.37 nslookup db
```

```text
Server:		127.0.0.11
Address:	127.0.0.11:53

Non-authoritative answer:
Name:	db
Address: 172.18.0.2
```

`127.0.0.11` is Docker's DNS server for the network. If you get `bad address` instead, the name is wrong or the two containers are not on the same network:

```bash
docker run --rm --network appnet busybox:1.37 wget -qO- -T 3 http://api:8000
```

```text
wget: bad address 'api:8000'
```

For harder problems, the [nicolaka/netshoot](https://github.com/nicolaka/netshoot) image includes `curl`, `dig`, `nc`, `ss`, `tcpdump` and many other tools. Check that a port is open:

```bash
docker run --rm --network appnet nicolaka/netshoot nc -zv db 5432
```

```text
Connection to db (172.18.0.2) 5432 port [tcp/postgresql] succeeded!
```

With `--network container:db`, the tool container joins the network of the `db` container. `ss -tln` then shows the ports the database really listens on. A server that listens only on `127.0.0.1` inside its container cannot be reached from other containers. Configure it to listen on `0.0.0.0`.

## Summary

- Create a user-defined network for your containers. They find each other by name through Docker's DNS.
- Publish only the ports that must be reachable from outside, and bind them to `127.0.0.1` when they are only for you.
- `host` removes network isolation, `none` removes the network. Overlay is for Swarm, macvlan for containers that must appear on the LAN.
- To debug, run a throwaway `busybox` or `netshoot` container on the same network.

The [networking overview](https://docs.docker.com/engine/network/) in the Docker docs covers every driver and option. In the next chapter you keep data safe when containers are removed.
