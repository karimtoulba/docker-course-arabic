# Docker 12 · Networking
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **1:24:19**

الحلقة دي بتستخدم الـ container اللي اسمه `db` من حلقة 11.

**ملاحظات:**

- الـ IP عندك ممكن يبقى مختلف عن `172.17.0.2`، فاستخدم اللي طلعلك من `hostname -i`.

</div>

<div dir="rtl">

### الشبكات الجاهزة

</div>

```bash
docker network ls
```

<div dir="rtl">

### المشكلة

</div>

```bash
docker run -d --name api nilecare-api:2.2
docker run --rm alpine ping -c 1 db
docker exec db hostname -i
docker run --rm alpine ping -c 1 172.17.0.2
```

<div dir="rtl">

### الحل: شبكة بإيدينا

</div>

```bash
docker network create nilecare-net
docker network connect nilecare-net db
docker rm -f api && docker run -d --name api --network nilecare-net nilecare-api:2.2
docker run --rm --network nilecare-net alpine ping -c 1 db
```

<div dir="rtl">

### البورتات جوه الشبكة

</div>

```bash
docker run --rm --network nilecare-net alpine wget -qO- api:8000
```

<div dir="rtl">

### العزل بالشبكات

</div>

```bash
docker network create frontend
docker network connect frontend api
docker run --rm --network frontend alpine ping -c 1 api
docker run --rm --network frontend alpine ping -c 1 db
```

<div dir="rtl">

### التنضيف

</div>

```bash
docker rm -f api db && docker network rm frontend nilecare-net
```
