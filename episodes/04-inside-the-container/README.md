# Docker 04 · Inside the Container
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **19:21**

</div>

<div dir="rtl">

### ندخل جوه container

</div>


<div dir="rtl">

### ندخل جوه container

</div>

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

<div dir="rtl">

### container شغال

</div>

```bash
docker run -d --name web -p 8080:80 nginx:1.27
```

<div dir="rtl">

### الأداة الأولى: exec

</div>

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

<div dir="rtl">

### الأداة التانية: logs

</div>

```bash
docker logs web
docker logs -f web
docker logs --tail 2 web
```

<div dir="rtl">

### الأداة التالتة: inspect

</div>

```bash
docker inspect web
docker inspect --format "{{.State.Status}}" web
docker inspect --format "{{.NetworkSettings.IPAddress}}" web
```

<div dir="rtl">

### الأداة الرابعة: cp

</div>

```bash
docker cp web:/etc/nginx/nginx.conf .
ls
echo "<h1>About NileCare</h1>" > about.html
docker cp about.html web:/usr/share/nginx/html/
curl localhost:8080/about.html
```

<div dir="rtl">

### التعديلات دي عايشة فين؟

</div>

```bash
docker rm -f web
docker run -d --name web -p 8080:80 nginx:1.27
curl -s localhost:8080 | grep title
curl -s localhost:8080/about.html | grep title
```

<div dir="rtl">

### ننضّف

</div>

```bash
rm nginx.conf about.html
docker rm -f $(docker ps -aq)
```
