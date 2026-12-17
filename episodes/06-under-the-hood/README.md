# Docker 06 · Under the Hood
<div dir="rtl">

وقت الحلقة في الفيديو الطويل: **40:11**

**ملاحظات:**

- الرقم `41230` هو الـ PID اللي طلع عندي. استخدم الرقم اللي طلعلك من الأمر اللي قبله.

</div>

<div dir="rtl">

### السؤال الأول: يشوف إيه؟

</div>

```bash
docker run -d --name web nginx:1.27
docker exec web hostname
hostname
docker exec web ps -o pid,cmd
ps -eo pid,cmd | grep "nginx: master"
sudo ls -l /proc/41230/ns
ls -l /proc/$$/ns
```

<div dir="rtl">

### السؤال التاني: ياخد قد إيه؟

</div>

```bash
docker stats --no-stream web
docker run -d --name limited --memory 256m --cpus 0.5 --pids-limit 100 nginx:1.27
docker stats --no-stream limited
docker run --name hog --memory 20m alpine sh -c "head -c 200m /dev/zero | tail"
docker inspect --format "{{.State.ExitCode}} {{.State.OOMKilled}}" hog
```

<div dir="rtl">

### السؤال التالت: ملفاته منين؟

</div>

```bash
docker exec web sh -c "echo hello > /tmp/note.txt"
docker exec web sh -c "echo '# edited' >> /etc/nginx/nginx.conf"
docker diff web
docker run --rm nginx:1.27 tail -1 /etc/nginx/nginx.conf
docker rm -f web limited hog
```
