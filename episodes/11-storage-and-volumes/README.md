# Docker 11 · Storage and Volumes

Episode time in the full video: **1:16:56**

This episode starts by removing the `api` container that was left running from episode 10.

```bash
docker rm -f api
```

### The problem

```bash
docker run -d --name box alpine sleep 3600
docker exec box sh -c "echo 'Ahmed 10:00' > /note.txt"
docker exec box cat /note.txt
docker rm -f box && docker run -d --name box alpine sleep 3600
docker exec box cat /note.txt
```

### The fix: a volume

```bash
docker volume create notes
docker volume ls
docker rm -f box && docker run -d --name box -v notes:/data alpine sleep 3600
docker exec box sh -c "echo 'Ahmed 10:00' > /data/note.txt"
docker rm -f box && docker run -d --name box -v notes:/data alpine sleep 3600
docker exec box cat /data/note.txt
docker volume inspect --format "{{.Mountpoint}}" notes
```

### With a database

```bash
docker run -d --name db -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:17
docker volume ls
```

### Bind mounts

```bash
mkdir site && echo "<h1>NileCare</h1>" > site/index.html
docker run -d --name dev -p 8080:80 -v ./site:/usr/share/nginx/html nginx:1.27
curl localhost:8080
echo "<h1>NileCare Clinics</h1>" > site/index.html
curl localhost:8080
```

### Clean up

```bash
docker rm -f box dev && docker volume rm notes && rm -r site
```
