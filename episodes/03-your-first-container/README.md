# Docker 03 · Your First Container

Episode time in the full video: **11:37**

**Notes:**

- The name `quirky_lamarr` in the last command is generated randomly, so use the name you see in `docker ps -a`.

### Before the first command

```bash
docker ps
sudo usermod -aG docker $USER
newgrp docker
docker ps
```

### Your first container

```bash
docker run hello-world
docker run hello-world
```

### Where are the containers?

```bash
docker ps
docker ps -a
```

### A container that keeps running

```bash
docker run nginx
docker run -d nginx
docker ps
```

### Opening a door into the container

```bash
docker run -d --name web -p 8080:80 nginx
curl localhost:8080
```

### Stop, start and remove

```bash
docker stop web
docker ps -a --filter name=web
docker start web
curl -s localhost:8080 | grep title
docker rm web
docker rm -f web
```

### A container that removes itself

```bash
docker run --rm hello-world
docker ps -a
docker container prune
docker rm -f quirky_lamarr
```
