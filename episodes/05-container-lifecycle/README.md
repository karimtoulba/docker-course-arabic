# Docker 05 · Container Lifecycle

Episode time in the full video: **31:23**

**Notes:**

- `sudo systemctl restart docker` only works on Linux. On Docker Desktop, restart Docker from the app itself.

### Starting from scratch

```bash
docker ps -a
```

### Created

```bash
docker create --name web nginx:1.27
docker ps -a
```

### Up

```bash
docker start web
docker ps
```

### Paused

```bash
docker pause web
docker ps
docker unpause web
```

### Exited and the exit code

```bash
docker stop web
docker ps -a
```

### When the process refuses to stop: 137

```bash
docker run -d --name sleeper alpine sleep 1000
time docker stop sleeper
docker ps -a --filter name=sleeper
```

### Code 1: the app crashed

```bash
docker run --name fail alpine ls /nothing
echo $?
```

### Code 127: command not found

```bash
docker run --name ghost alpine notacommand
echo $?
docker ps -a --filter name=ghost
```

### Restarting

```bash
docker run -d --name crasher --restart on-failure:3 alpine sh -c "echo starting; sleep 2; exit 1"
docker ps -a --filter name=crasher
docker inspect --format "{{.RestartCount}} {{.State.Status}}" crasher
docker logs crasher
```

### always or unless-stopped?

```bash
docker run -d --name a1 --restart always nginx:1.27
docker run -d --name u1 --restart unless-stopped nginx:1.27
docker stop a1 u1
sudo systemctl restart docker
docker ps -a --filter name=a1 --filter name=u1
docker update --restart always u1
docker rm -f $(docker ps -aq)
```
