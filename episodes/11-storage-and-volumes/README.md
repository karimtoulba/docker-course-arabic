# Docker 11 · Storage and Volumes
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **1:16:56**

الحلقة دي بتبدأ بمسح الـ container اللي اسمه `api` واللي فضل شغال من حلقة 10.

</div>
```bash
docker rm -f api
```

<div dir="rtl">

### المشكلة

</div>

```bash
docker run -d --name box alpine sleep 3600
docker exec box sh -c "echo 'Ahmed 10:00' > /note.txt"
docker exec box cat /note.txt
docker rm -f box && docker run -d --name box alpine sleep 3600
docker exec box cat /note.txt
```

<div dir="rtl">

### الحل: volume

</div>

```bash
docker volume create notes
docker volume ls
docker rm -f box && docker run -d --name box -v notes:/data alpine sleep 3600
docker exec box sh -c "echo 'Ahmed 10:00' > /data/note.txt"
docker rm -f box && docker run -d --name box -v notes:/data alpine sleep 3600
docker exec box cat /data/note.txt
docker volume inspect --format "{{.Mountpoint}}" notes
```

<div dir="rtl">

### مع database

</div>

```bash
docker run -d --name db -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:17
docker volume ls
```

<div dir="rtl">

### الـ Bind Mount

</div>

```bash
mkdir site && echo "<h1>NileCare</h1>" > site/index.html
docker run -d --name dev -p 8080:80 -v ./site:/usr/share/nginx/html nginx:1.27
curl localhost:8080
echo "<h1>NileCare Clinics</h1>" > site/index.html
curl localhost:8080
```

<div dir="rtl">

### التنضيف

</div>

```bash
docker rm -f box dev && docker volume rm notes && rm -r site
```
