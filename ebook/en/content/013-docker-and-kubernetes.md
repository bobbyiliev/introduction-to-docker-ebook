# From Docker to Kubernetes

Kubernetes runs containers across many servers and keeps them running when a server fails. This chapter is a short bridge: when you need it, how its ideas map to what you already know from Docker, and how to run your own image on a local cluster.

## When Compose on one server is enough

Docker Compose on one server is enough for many real projects: a small web app, an internal tool, a side project, a staging copy. If the server goes down, the app goes down until you fix it or restore it from a backup, and a deploy can mean a few seconds of downtime. Many teams accept that.

You need an orchestrator such as Kubernetes or Docker Swarm when:

- the app must keep running when one server fails
- one server is not enough for the load, and you need to spread containers over several
- you want rolling updates with no downtime, health checks that replace broken containers, and scaling with one command
- several teams deploy many services to the same pool of servers

Kubernetes is the standard for this, and every cloud offers it as a managed service. It also has many moving parts. If your needs are small, Docker Swarm (next chapter) gives you a cluster with much less to learn.

## Kubernetes ideas mapped to Docker

| Docker idea | Kubernetes object | What it does |
|---|---|---|
| A container (`docker run`) | Pod | One or more containers that share a network and run together on one node |
| A Compose service with several replicas | Deployment | Keeps N copies of a Pod running and handles rolling updates |
| A service name and a published port | Service | A stable name and IP that load-balances across the Pods |
| `environment:` and secrets in Compose | ConfigMap and Secret | Settings and sensitive values, given to Pods as variables or files |
| A named volume | PersistentVolumeClaim | A request for storage that outlives the Pod |
| `compose.yaml` | YAML manifests | You describe the state you want and apply it with `kubectl` |

The images are the same. Any image you build with `docker build` runs on Kubernetes.

## A local cluster with kind

kind (Kubernetes in Docker) runs a whole Kubernetes cluster inside Docker containers. It is the quickest way to try Kubernetes on your laptop or in CI. You also need `kubectl`, the Kubernetes command-line client. On Linux (use `arm64` instead of `amd64` on ARM machines):

```bash
curl -Lo kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
curl -Lo kubectl https://dl.k8s.io/release/v1.37.3/bin/linux/amd64/kubectl
chmod +x kind kubectl
sudo mv kind kubectl /usr/local/bin/
```

On macOS you can install both with `brew install kind kubectl`. Check the [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/) for the current version.

Create a cluster:

```bash
kind create cluster --name demo
```

```text
Creating cluster "demo" ...
...
Set kubectl context to "kind-demo"
...
```

The whole cluster is one container:

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"
kubectl get nodes
```

```text
NAMES                IMAGE                  STATUS
demo-control-plane   kindest/node:v1.37.0   Up 52 seconds
NAME                 STATUS   ROLES           AGE   VERSION
demo-control-plane   Ready    control-plane   48s   v1.37.0
```

If you use Docker Desktop, you can also open the **Kubernetes** view in the Dashboard and select **Create cluster** instead of installing kind yourself.

## Load your image into the cluster

The cluster nodes have their own image store, so they cannot see images on your machine. In a real setup you push the image to a registry. With kind, you can copy it in directly. Save this as `Dockerfile`:

```dockerfile
FROM nginx:1.30-alpine
COPY index.html /usr/share/nginx/html/index.html
```

Build two versions of the image, so you can try a rolling update later:

```bash
echo "Hello from version 1" > index.html
docker build -t myapp:1.0 .
echo "Hello from version 2" > index.html
docker build -t myapp:2.0 .
kind load docker-image myapp:1.0 myapp:2.0 --name demo
```

```text
Image: "myapp:1.0" with ID "sha256:b1955e4c0c4be8c4506db2b8220274f7ff2dab8de56f5a694fddf8085ba85e1d" not yet present on node "demo-control-plane", loading...
Image: "myapp:2.0" with ID "sha256:441cff3f3f12ee2717888962bbc6b1a009ad5a15b11d044678ed98ee5f272285" not yet present on node "demo-control-plane", loading...
```

## A Deployment and a Service

Save this as `app.yaml`. The `---` line separates two objects in one file:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: web
          image: myapp:1.0
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
```

The Deployment runs two Pods with the label `app: myapp`. The Service finds Pods by that label and spreads traffic over them. Apply the file and look at the result:

```bash
kubectl apply -f app.yaml
kubectl get pods
kubectl get services
```

```text
deployment.apps/myapp created
service/myapp created
NAME                     READY   STATUS    RESTARTS   AGE
myapp-559b9dc6f4-rbfms   1/1     Running   0          12s
myapp-559b9dc6f4-tmw8n   1/1     Running   0          12s
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP   41s
myapp        ClusterIP   10.96.65.215   <none>        80/TCP    12s
```

A `ClusterIP` Service is reachable only inside the cluster. To test it from your machine, forward a local port to it (run this in a second terminal, it keeps running):

```bash
kubectl port-forward service/myapp 8080:80
```

```bash
curl localhost:8080
```

```text
Hello from version 1
```

On a cloud cluster, `type: LoadBalancer` in the Service gives it a public IP, and an Ingress or Gateway routes traffic by host name.

Logs work like `docker logs`. Use a Pod name, or the Deployment to pick one of its Pods:

```bash
kubectl logs deployment/myapp
```

```text
Found 2 pods, using pod/myapp-559b9dc6f4-rbfms
...
127.0.0.1 - - [07/Dec/2026:15:27:21 +0000] "GET / HTTP/1.1" 200 21 "-" "curl/8.23.0" "-"
```

## Scale and update

Change the number of replicas:

```bash
kubectl scale deployment myapp --replicas=4
kubectl get pods
```

```text
deployment.apps/myapp scaled
NAME                     READY   STATUS    RESTARTS   AGE
myapp-559b9dc6f4-bnsfc   1/1     Running   0          5s
myapp-559b9dc6f4-nsnj2   1/1     Running   0          5s
myapp-559b9dc6f4-rbfms   1/1     Running   0          31s
myapp-559b9dc6f4-tmw8n   1/1     Running   0          31s
```

To deploy a new version, change the image tag. Kubernetes starts new Pods and stops old ones a few at a time, so the app stays up:

```bash
kubectl set image deployment/myapp web=myapp:2.0
kubectl rollout status deployment/myapp
```

```text
deployment.apps/myapp image updated
Waiting for deployment "myapp" rollout to finish: 1 out of 4 new replicas have been updated...
...
Waiting for deployment "myapp" rollout to finish: 3 of 4 updated replicas are available...
deployment "myapp" successfully rolled out
```

Restart the port forward and `curl localhost:8080` now prints `Hello from version 2`. If the new version is broken, `kubectl rollout undo deployment/myapp` goes back to the previous one. In a real project you change the tag in `app.yaml` and run `kubectl apply` again, so the file in Git always matches the cluster.

## Delete the cluster

```bash
kind delete cluster --name demo
```

```text
Deleting cluster "demo" ...
Deleted nodes: ["demo-control-plane"]
```

## Where to go next

- **Introduction to Kubernetes** is a free, open-source eBook that starts where this chapter ends. It uses kind too, and walks through Deployments, Services, storage, health checks, scaling, Helm and more with one example app. Get it on [GitHub](https://github.com/bobbyiliev/introduction-to-kubernetes-ebook).
- **Helm** is a package manager for Kubernetes. A Helm chart is a set of YAML templates with settings, so you can install an app such as a database with one `helm install` command. See [helm.sh](https://helm.sh/).
- **Managed Kubernetes** runs the control plane for you: Amazon EKS, Google GKE, Azure AKS and DigitalOcean Kubernetes are common choices. You still deploy with the same YAML and `kubectl`.

The [Kubernetes documentation](https://kubernetes.io/docs/home/) covers every object in this chapter, and the [DevOps Daily](https://devops-daily.com/) site has guides and exercises for more hands-on Kubernetes practice.

Kubernetes is a large topic, but the images you build with Docker are the starting point for all of it. The next chapter shows Docker Swarm, the orchestrator that is built into Docker Engine.
