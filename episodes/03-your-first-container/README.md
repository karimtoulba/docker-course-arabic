# Docker 03 · Your First Container
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **11:37**

**ملاحظات:**

- اسم `quirky_lamarr` في آخر أمر بيتعمل عشوائي، فاكتب الاسم اللي ظهرلك في `docker ps -a`.

</div>

<div dir="rtl">

### قبل أول أمر

</div>

```bash
docker ps
sudo usermod -aG docker $USER
newgrp docker
docker ps
```

<div dir="rtl">

### أول container

</div>

```bash
docker run hello-world
docker run hello-world
```

<div dir="rtl">

### فين الـ containers؟

</div>

```bash
docker ps
docker ps -a
```

<div dir="rtl">

### container بيفضل شغال

</div>

```bash
docker run nginx
docker run -d nginx
docker ps
```

<div dir="rtl">

### نفتح باب للـ container

</div>

```bash
docker run -d --name web -p 8080:80 nginx
curl localhost:8080
```

<div dir="rtl">

### نوقف ونشغّل ونمسح

</div>

```bash
docker stop web
docker ps -a --filter name=web
docker start web
curl -s localhost:8080 | grep title
docker rm web
docker rm -f web
```

<div dir="rtl">

### container يمسح نفسه

</div>

```bash
docker run --rm hello-world
docker ps -a
docker container prune
docker rm -f quirky_lamarr
```
