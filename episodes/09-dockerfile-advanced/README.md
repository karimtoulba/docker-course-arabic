# Docker 09 · Dockerfile Advanced
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **1:00:48**

قبل ما تبدأ: انسخ كل الملفات اللي في `files` لفولدر `~/nilecare`، والـ Dockerfile الجديد هيبقى مكان القديم. وانسخ فولدر `files/fetch` لـ `~/fetch`.

الـ Dockerfile في الحلقة دي بيتغيّر على مراحل، وكل مرحلة ليها ملف جاهز. قبل كل مرحلة هتلاقي الأمر اللي بيحطه مكان الـ Dockerfile.

</div>

<div dir="rtl">

### التعديل الأول: الإغلاق النضيف

</div>

```bash
echo "gunicorn==23.0.0" >> requirements.txt && cat requirements.txt
cat Dockerfile
docker build -t nilecare-api:1.2 .
docker run -d --name api -p 8000:8000 nilecare-api:1.2
docker exec api ps -o pid,cmd
time docker stop api
tail -1 Dockerfile.shell
docker build -f Dockerfile.shell -t nilecare-api:shell .
docker run -d --name api-shell nilecare-api:shell
docker exec api-shell ps -o pid,cmd
time docker stop api-shell
docker rm api api-shell && rm Dockerfile.shell
```

<div dir="rtl">

### التعديل التاني: ENTRYPOINT

</div>

```bash
cat ~/fetch/Dockerfile
docker build -t fetch ~/fetch
docker run --rm fetch
docker run --rm fetch https://example.com/nothing-here
```

<div dir="rtl">

### التعديل التالت: ARG

قبل الجزء ده: `cp Dockerfile.1.3 Dockerfile`

</div>

```bash
head -3 Dockerfile
docker build --build-arg APP_VERSION=1.3.0 -t nilecare-api:1.3 .
docker image inspect --format "{{.Config.Labels.version}}" nilecare-api:1.3
docker history --no-trunc nilecare-api:1.3 | grep APP_VERSION
```

<div dir="rtl">

### التعديل الرابع: USER وHEALTHCHECK

قبل الجزء ده: `cp Dockerfile.1.4 Dockerfile`

</div>

```bash
docker run --rm nilecare-api:1.3 whoami
tail -5 Dockerfile
docker build -t nilecare-api:1.4 .
docker run --rm nilecare-api:1.4 whoami
docker run -d --name api -p 8000:8000 nilecare-api:1.4
docker ps
docker ps
```

<div dir="rtl">

### التعديل الخامس: ملف الـ dockerignore

</div>

```bash
echo "DB_PASSWORD=Sup3rS3cret" > .env
docker build -t nilecare-api:1.4 .
docker run --rm nilecare-api:1.4 cat .env
printf ".env\n.git\n__pycache__\nDockerfile\n.dockerignore\n" > .dockerignore
docker build -t nilecare-api:1.4 .
docker run --rm nilecare-api:1.4 ls -a
docker rm -f api
```
