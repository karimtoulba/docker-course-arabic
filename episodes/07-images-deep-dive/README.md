# Docker 07 · Images Deep Dive

Episode time in the full video: **47:44**

### The full name

```bash
docker image inspect --format "{{.RepoTags}} {{.RepoDigests}}" nginx:1.27
```

### Layers

```bash
docker pull python:3.12-slim
docker pull python:3.11-slim
docker image history python:3.12-slim
```

### Tag and digest

```bash
docker images --digests python
```

### Sizes

```bash
docker pull python:3.12-alpine
docker images python
```

### Managing images

```bash
docker tag python:3.12-slim mypython:v1
docker images | grep -E "mypython|3.12-slim"
docker rmi mypython:v1
docker save -o python-slim.tar python:3.12-slim
ls -lh python-slim.tar
docker load -i python-slim.tar
```

### Architecture

```bash
docker image inspect --format "{{.Architecture}}" python:3.12-slim
docker rmi python:3.11-slim python:3.12-alpine && rm python-slim.tar
```
