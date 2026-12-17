# Docker Crash Course · بالعربي

<div dir="rtl">

ملفات وأوامر كورس Docker المجاني على يوتيوب: من الصفر خطوة بخطوة، ومن غير ما تحتاج أي خبرة سابقة في Linux.

📺 **الفيديو:** [رابط الفيديو على يوتيوب]

## إزاي تستخدم الـ repo ده

- كل حلقة ليها فولدر جوه `episodes`، فيه كل الأوامر بنفس الترتيب اللي في الفيديو.
- الحلقات اللي محتاجة ملفات، زي 8 و9 و13، فيها فولدر اسمه `files`، فيه الملفات اللي هتنسخها قبل ما تبدأ.
- فولدر `nilecare` فيه المشروع بشكله النهائي بعد آخر حلقة. لو عايز تشغّله على طول:

</div>

```bash
cd nilecare
docker compose up -d
curl localhost:8000
```

<div dir="rtl">

## المحتاجه

- جهاز Linux، ويُفضّل Ubuntu، أو Docker Desktop على Windows أو Mac.
- Docker متسطّب. الطريقة في حلقة 2.

## الحلقات

</div>

| # | الحلقة | الوقت في الفيديو | |
|---|---|---|---|
| 01 | Why Docker | 0:00 | — |
| 02 | Docker Architecture | 5:51 | [الأوامر](episodes/02-docker-architecture) |
| 03 | Your First Container | 11:37 | [الأوامر](episodes/03-your-first-container) |
| 04 | Inside the Container | 19:21 | [الأوامر](episodes/04-inside-the-container) |
| 05 | Container Lifecycle | 31:23 | [الأوامر](episodes/05-container-lifecycle) |
| 06 | Under the Hood | 40:11 | [الأوامر](episodes/06-under-the-hood) |
| 07 | Images Deep Dive | 47:44 | [الأوامر](episodes/07-images-deep-dive) |
| 08 | Dockerfile Basics | 53:33 | [الأوامر](episodes/08-dockerfile-basics) |
| 09 | Dockerfile Advanced | 1:00:48 | [الأوامر](episodes/09-dockerfile-advanced) |
| 10 | Registries | 1:09:52 | [الأوامر](episodes/10-registries) |
| 11 | Storage and Volumes | 1:16:56 | [الأوامر](episodes/11-storage-and-volumes) |
| 12 | Networking | 1:24:19 | [الأوامر](episodes/12-networking) |
| 13 | Docker Compose Basics | 1:30:13 | [الأوامر](episodes/13-compose-basics) |

<div dir="rtl">

## ملاحظات مهمة

- **مسار `/health`:** الـ HEALTHCHECK في حلقة 9 بيكلّم المسار ده. ملف `app.py` اللي هنا فيه المسار، وده سطرين مش ظاهرين في الفيديو. من غيرهم الـ container هيبقى `unhealthy`.
- **حلقة 10:** بتستخدم `nilecare-api:2.2`. اعمل النسخة دي من `1.4` بالأمر اللي في أول فولدر الحلقة.
- **حلقة 10 عند 5:03 في الحلقة نفسها:** فيه جملة عن «السيناريو اللي جاي». اعتبرها مش موجودة.
- **النتايج:** الـ IDs والأحجام والـ IPs عندك هتطلع مختلفة عن الفيديو، وده طبيعي.

## الكورس الكامل

Docker Compose المتقدم، والأمان، وتشغيل Docker في الـ production، وحل المشاكل، والـ CI/CD:
[رابط الكورس الكامل]

---

[@karimtoulba](https://www.instagram.com/karimtoulba)

</div>
