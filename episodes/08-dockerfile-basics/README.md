# Docker 08 · Dockerfile Basics
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **53:33**

قبل ما تبدأ: اعمل الفولدر، وانسخ فيه الملفات اللي في فولدر `files` هنا:

```bash
mkdir ~/nilecare && cd ~/nilecare
# انسخ app.py و requirements.txt و Dockerfile و Dockerfile.bad هنا
```

</div>

<div dir="rtl">

### المشروع

</div>

```bash
mkdir ~/nilecare && cd ~/nilecare
ls
cat app.py
cat requirements.txt
```

<div dir="rtl">

### أول Dockerfile

</div>

```bash
cat Dockerfile
```

<div dir="rtl">

### نبني

</div>

```bash
docker build -t nilecare-api:1.0 .
docker images nilecare-api
```

<div dir="rtl">

### نشغّل

</div>

```bash
docker run -d --name api -p 5000:5000 nilecare-api:1.0
curl localhost:5000
docker exec api pwd
docker exec api ls
```

<div dir="rtl">

### الـ ENV: قيمة افتراضية

</div>

```bash
docker run -d --name api2 -p 5001:5000 -e APP_NAME=Clinic-2 nilecare-api:1.0
curl localhost:5001
```

<div dir="rtl">

### الـ CMD: يتغيّر وقت التشغيل

</div>

```bash
docker run --rm nilecare-api:1.0 python --version
```

<div dir="rtl">

### الـ Cache

</div>

```bash
sed -i 's/Hello from/Welcome to/' app.py
docker build -t nilecare-api:1.1 .
cat Dockerfile.bad
docker build -f Dockerfile.bad -t nilecare-api:bad .
sed -i 's/Welcome to/Hello from/' app.py
docker build -f Dockerfile.bad -t nilecare-api:bad .
docker rm -f api api2 && rm Dockerfile.bad
```
