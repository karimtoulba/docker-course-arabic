# Docker 05 · Container Lifecycle
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **31:23**

**ملاحظات:**

- الأمر `sudo systemctl restart docker` بيشتغل على Linux بس. على Docker Desktop اعمل Restart من البرنامج نفسه.

</div>

<div dir="rtl">

### نبدأ من الصفر

</div>

```bash
docker ps -a
```

<div dir="rtl">

### Created

</div>

```bash
docker create --name web nginx:1.27
docker ps -a
```

<div dir="rtl">

### Up

</div>

```bash
docker start web
docker ps
```

<div dir="rtl">

### Paused

</div>

```bash
docker pause web
docker ps
docker unpause web
```

<div dir="rtl">

### Exited والـ exit code

</div>

```bash
docker stop web
docker ps -a
```

<div dir="rtl">

### لما الـ process يعاند: 137

</div>

```bash
docker run -d --name sleeper alpine sleep 1000
time docker stop sleeper
docker ps -a --filter name=sleeper
```

<div dir="rtl">

### الكود 1: التطبيق وقع

</div>

```bash
docker run --name fail alpine ls /nothing
echo $?
```

<div dir="rtl">

### الكود 127: الأمر مش موجود

</div>

```bash
docker run --name ghost alpine notacommand
echo $?
docker ps -a --filter name=ghost
```

<div dir="rtl">

### Restarting

</div>

```bash
docker run -d --name crasher --restart on-failure:3 alpine sh -c "echo starting; sleep 2; exit 1"
docker ps -a --filter name=crasher
docker inspect --format "{{.RestartCount}} {{.State.Status}}" crasher
docker logs crasher
```

<div dir="rtl">

### always ولا unless-stopped؟

</div>

```bash
docker run -d --name a1 --restart always nginx:1.27
docker run -d --name u1 --restart unless-stopped nginx:1.27
docker stop a1 u1
sudo systemctl restart docker
docker ps -a --filter name=a1 --filter name=u1
docker update --restart always u1
docker rm -f $(docker ps -aq)
```
