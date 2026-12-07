# Docker and AI

Docker is a common way to run AI tools: language models, notebooks, GPU workloads and the tools that AI agents use. This chapter shows how to run a model locally with Docker Model Runner and gives a short tour of the other AI features around Docker.

## Run a model with Docker Model Runner

Docker Model Runner (DMR) pulls AI models from Docker Hub or Hugging Face and runs them on your machine. It gives you a `docker model` command and an API that works like the OpenAI API, so most AI libraries can use it by changing the base URL. Models are stored as OCI artifacts, the same format as images, and the `ai/` namespace on Docker Hub has many ready-made ones.

### Enable it

- **Docker Desktop**: open **Settings**, go to the **AI** tab and select **Enable Docker Model Runner**.
- **Docker Engine on Linux**: install the plugin from Docker's package repository (the same one you used to install Docker Engine):

```bash
sudo apt-get update
sudo apt-get install docker-model-plugin
docker model version
```

```text
Client:
 Version:    v1.2.10
 OS/Arch:    linux/arm64

Server:
 Version:    v1.2.11
 Engine:     Docker Engine
```

On Fedora and other RPM-based systems, use `sudo dnf install docker-model-plugin`. On Docker Engine, the runner itself is a container named `docker-model-runner`, which the first `docker model` command starts for you.

### Pull, list and run a model

SmolLM2 is a small model (about 270 MB), so it is a good first test. Pull it and list your local models:

```bash
docker model pull ai/smollm2
docker model ls
```

```text
...
Downloaded 270.60MB of 270.60MB
Model pulled successfully
MODEL NAME  PARAMETERS  QUANTIZATION    ARCHITECTURE  MODEL ID      CREATED        CONTEXT  SIZE
smollm2     361.82 M    IQ2_XXS/Q4_K_M  llama         354bf30d0aa3  20 months ago           256.35 MiB
```

Send it a prompt:

```bash
docker model run ai/smollm2 "In one sentence, what is a Docker container?"
```

```text
A Docker container is a lightweight, self-contained, portable package of software that runs on a server, providing a isolated environment for the software to execute.
```

Without a prompt, `docker model run ai/smollm2` opens an interactive chat. Type `/bye` to leave it. Small models are fast and run on a laptop CPU, but they make mistakes. Larger models such as `ai/llama3.3` or `ai/qwen3` give better answers and need much more memory, and a GPU helps.

`docker model ps` shows the models loaded in memory. The runner unloads a model after a few minutes without requests. Remove a model with `docker model rm ai/smollm2`.

### Call the API

On Docker Engine, the API listens on port 12434. The OpenAI-compatible endpoints are under `/engines/v1/`. This request uses `jq` to show only the answer and the token count:

```bash
curl -s http://localhost:12434/engines/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "ai/smollm2", "messages": [{"role": "user", "content": "Name three Linux distributions."}]}' \
  | jq '{answer: .choices[0].message.content, usage}'
```

```json
{
  "answer": "1. Ubuntu\n2. Red Hat Enterprise Linux\n3. Debian",
  "usage": {
    "completion_tokens": 16,
    "prompt_tokens": 35,
    "total_tokens": 51,
    "prompt_tokens_details": {
      "cached_tokens": 24
    }
  }
}
```

With Docker Desktop, enable **Enable host-side TCP support** in the same settings tab to use port 12434 from your machine. From inside a container, the address is `http://model-runner.docker.internal` on Docker Desktop and `http://172.17.0.1:12434` on Docker Engine. The [DMR API reference](https://docs.docker.com/ai/model-runner/api-reference/) lists all endpoints.

### Use a model from Compose

Compose has a top-level `models:` element. Compose pulls and starts the model, then gives the service two variables: `LLM_URL` (the API address) and `LLM_MODEL` (the model name). The variable names come from the model key, here `llm`.

Save this as `ask.py`:

```python
import json
import os
import urllib.request

url = os.environ["LLM_URL"] + "chat/completions"
print("Model URL:", os.environ["LLM_URL"])
body = {
    "model": os.environ["LLM_MODEL"],
    "messages": [{"role": "user", "content": "In one short sentence, what is Docker Compose?"}],
}
request = urllib.request.Request(
    url, data=json.dumps(body).encode(), headers={"Content-Type": "application/json"}
)
with urllib.request.urlopen(request) as response:
    answer = json.load(response)
print(answer["choices"][0]["message"]["content"])
```

Save this as `compose.yaml` in the same folder:

```yaml
services:
  app:
    image: python:3.15-slim
    command: python /app/ask.py
    volumes:
      - ./ask.py:/app/ask.py:ro
    models:
      - llm

models:
  llm:
    model: ai/smollm2
```

```bash
docker compose up
```

```text
 llm Configuring
 llm Configured
 Network ai_default Creating
 Network ai_default Created
 Container ai-app-1 Creating
 Container ai-app-1 Created
Attaching to app-1
 Container ai-app-1 Starting
 Container ai-app-1 Started
app-1  | Model URL: http://172.17.0.1:12434/v1/
app-1  | Docker Compose is a platform that allows you to run multiple Docker containers in the same environment, making it easy to manage and scale your Dockerized applications.
app-1 exited with code 0
```

The same file works on Docker Desktop, where the URL points to the Desktop runner. See [Models and Compose](https://docs.docker.com/ai/compose/models-and-compose/) for settings such as `context_size`.

## GPU containers

Model training and larger models run much faster on a GPU. On Linux with an NVIDIA GPU, install the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), which lets Docker give containers access to the GPU. Then add `--gpus all` (or `--gpus 1` for one GPU):

```bash
docker run --rm --gpus all nvidia/cuda:13.5.0-base-ubuntu24.04 nvidia-smi
```

If the setup works, `nvidia-smi` prints a table with your GPU, driver and CUDA version. In Compose, request GPUs under `deploy.resources.reservations.devices`. See [GPU access](https://docs.docker.com/engine/containers/gpu/) in the Docker docs.

## A Jupyter notebook for data work

The Jupyter Docker Stacks images come with Python, Jupyter and common data libraries such as pandas, NumPy and scikit-learn. This command starts JupyterLab and mounts the current folder, so your notebooks stay on your machine:

```bash
docker run -p 8888:8888 -v "$PWD":/home/jovyan/work quay.io/jupyter/scipy-notebook:python-3.14
```

The log shows a URL with a login token:

```text
...
        http://127.0.0.1:8888/lab?token=e5b655dfb32308c242796c292a7f08fa97c87d5b39494c02
```

Open that URL in your browser. Your files are in the `work` folder.

## The MCP Toolkit

The Model Context Protocol (MCP) is an open standard that lets AI applications, such as coding assistants and chat apps, use tools: read a GitHub repository, query a database, open a web page. Each tool comes from an **MCP server**, a small program the AI app talks to.

Installing many MCP servers on your machine means running untrusted code with your permissions and setting up each one for every AI app. The Docker MCP Toolkit runs each server in its own container, from a catalog of servers that are packaged as images. The **MCP Gateway** (`docker mcp gateway run`) is one connection point for your AI apps: you set up the servers once, and apps such as Claude Code, Cursor or Codex connect to the gateway. In Docker Desktop, the toolkit is in the **MCP Toolkit** view. See the [MCP Catalog and Toolkit docs](https://docs.docker.com/ai/mcp-catalog-and-toolkit/).

## Docker Sandboxes

AI coding agents run commands, install packages and edit files on their own. Docker Sandboxes run such an agent in a microVM: a small virtual machine with its own Docker daemon, file system and network rules. The agent sees your project folder but not the rest of your machine.

Sandboxes use a separate `sbx` CLI, which does not need Docker Desktop. To start an agent in the current project:

```bash
sbx run --name my-sandbox claude
```

`sbx ls` lists your sandboxes. Local sandboxes need hardware virtualization (KVM on Linux). See the [Docker Sandboxes docs](https://docs.docker.com/ai/sandboxes/) for installation and the supported agents.

## Gordon

Gordon is Docker's AI assistant in Docker Desktop and in the terminal (`docker ai`). It can explain errors, suggest Dockerfile changes and run Docker commands after you approve them.

## Summary

- `docker model pull` and `docker model run` run AI models locally, and an OpenAI-compatible API on port 12434 lets your code use them.
- The `models:` element in Compose gives a service a model and its URL.
- `--gpus all` with the NVIDIA Container Toolkit gives containers GPU access.
- The MCP Toolkit runs AI tool servers in containers, and Docker Sandboxes run coding agents in microVMs.

This is the last topic chapter. The wrap-up that follows points you to the next steps.
