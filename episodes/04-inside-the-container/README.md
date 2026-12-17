# Docker 04 · Inside the Container

Episode time in the full video: **19:21**

### Getting inside a container

```bash
docker run -it ubuntu bash
cat /etc/os-release
ps aux
exit
docker ps -a --filter ancestor=ubuntu
docker run -d ubuntu
docker ps -a --filter ancestor=ubuntu
docker run --rm ubuntu echo "hello from ubuntu"
```

### A running container

```bash
docker run -d --name web -p 8080:80 nginx:1.27
```

### Tool one: exec

```bash
docker exec web ls /usr/share/nginx/html
docker exec -it web bash
cd /usr/share/nginx/html
echo "<h1>Hello from NileCare</h1>" > index.html
cat index.html
exit
docker ps --filter name=web
curl localhost:8080
```

### Tool two: logs

```bash
docker logs web
docker logs -f web
docker logs --tail 2 web
```

### Tool three: inspect

```bash
docker inspect web
docker inspect --format "{{.State.Status}}" web
docker inspect --format "{{.NetworkSettings.IPAddress}}" web
```

### Tool four: cp

```bash
docker cp web:/etc/nginx/nginx.conf .
ls
echo "<h1>About NileCare</h1>" > about.html
docker cp about.html web:/usr/share/nginx/html/
curl localhost:8080/about.html
```

### Where do these changes live?

```bash
docker rm -f web
docker run -d --name web -p 8080:80 nginx:1.27
curl -s localhost:8080 | grep title
curl -s localhost:8080/about.html | grep title
```

### Clean up

```bash
rm nginx.conf about.html
docker rm -f $(docker ps -aq)
```
