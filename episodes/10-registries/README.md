# Docker 10 · Registries
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **1:09:52**

قبل ما تبدأ: الحلقة دي بتستخدم نسخة اسمها `nilecare-api:2.2`، وآخر نسخة عملناها في حلقة 9 هي `1.4`. اعمل منها النسخة دي الأول:

```bash
docker tag nilecare-api:1.4 nilecare-api:2.2
```

وبدّل `karimtoulba` باسم حسابك على Docker Hub.

</div>

<div dir="rtl">

### Docker Hub: تسجيل الدخول

</div>

```bash
docker login
```

<div dir="rtl">

### الاسم هو العنوان

</div>

```bash
docker tag nilecare-api:2.2 karimtoulba/nilecare-api:2.2
docker images | grep nilecare-api
```

<div dir="rtl">

### Push

</div>

```bash
docker push karimtoulba/nilecare-api:2.2
docker push karimtoulba/nilecare-api:2.2
```

<div dir="rtl">

### Pull من جهاز تاني

</div>

```bash
docker rmi karimtoulba/nilecare-api:2.2
docker run -d --name api -p 8000:8000 karimtoulba/nilecare-api:2.2
curl localhost:8000
docker rm -f api
```

<div dir="rtl">

### Registry خاص بينا

</div>

```bash
docker run -d --name registry -p 5000:5000 --restart unless-stopped registry:2
docker tag nilecare-api:2.2 localhost:5000/nilecare-api:2.2
docker push localhost:5000/nilecare-api:2.2
curl localhost:5000/v2/_catalog
curl localhost:5000/v2/nilecare-api/tags/list
```

<div dir="rtl">

### أكتر من معالج

</div>

```bash
docker run --rm --platform linux/arm64 karimtoulba/nilecare-api:2.2
docker buildx create --name multi --use
docker buildx build --platform linux/amd64,linux/arm64 -t karimtoulba/nilecare-api:2.2 --push .
docker buildx imagetools inspect karimtoulba/nilecare-api:2.2
```
