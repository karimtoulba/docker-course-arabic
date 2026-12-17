# Docker 07 · Images Deep Dive
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **47:44**

</div>

<div dir="rtl">

### الاسم الكامل

</div>

```bash
docker image inspect --format "{{.RepoTags}} {{.RepoDigests}}" nginx:1.27
```

<div dir="rtl">

### الطبقات

</div>

```bash
docker pull python:3.12-slim
docker pull python:3.11-slim
docker image history python:3.12-slim
```

<div dir="rtl">

### الـ Tag والـ Digest

</div>

```bash
docker images --digests python
```

<div dir="rtl">

### الأحجام

</div>

```bash
docker pull python:3.12-alpine
docker images python
```

<div dir="rtl">

### إدارة الـ images

</div>

```bash
docker tag python:3.12-slim mypython:v1
docker images | grep -E "mypython|3.12-slim"
docker rmi mypython:v1
docker save -o python-slim.tar python:3.12-slim
ls -lh python-slim.tar
docker load -i python-slim.tar
```

<div dir="rtl">

### المعمارية

</div>

```bash
docker image inspect --format "{{.Architecture}}" python:3.12-slim
docker rmi python:3.11-slim python:3.12-alpine && rm python-slim.tar
```
