# Docker 13 · Docker Compose Basics
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **1:30:13**

قبل ما تبدأ: انسخ `files/compose.yaml` لفولدر `~/nilecare`.

</div>

<div dir="rtl">

### الملف

</div>

```bash
cat compose.yaml
```

<div dir="rtl">

### التشغيل

</div>

```bash
docker compose up -d
docker compose ps
curl localhost:8000
docker run --rm --network nilecare_default alpine ping -c 1 db
docker compose logs api
```

<div dir="rtl">

### لما نعدّل

</div>

```bash
sed -i 's/Hello from/Welcome to/' app.py
docker compose up -d --build
curl localhost:8000
```

<div dir="rtl">

### الإيقاف

</div>

```bash
docker compose down
docker volume ls
```
