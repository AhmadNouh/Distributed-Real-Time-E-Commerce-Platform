# التاسك 5: التوسع وتوزيع الأحمال (Scalability & Load Distribution)

[← الصفحة الرئيسية](../README.md)

الهدف: تشغيل النظام على أكثر من نسخة في الوقت نفسه.

## 1. ثلاث نسخ خلف موزّع أحمال

**الفكرة:** `app1` و`app2` و`app3` متطابقة، وNginx يوزع الطلبات عليها (`docker/nginx/default.conf`).

**الاستراتيجية: Round Robin**، أي بالدور. اخترناها لأن:
- النسخ متطابقة، فلا سبب لتفضيل إحداها.
- الجلسات محفوظة في Redis، فلا يلزم ربط المستخدم بنسخة معينة.
- بسيطة ولا تحتاج إعداداً إضافياً.

**حدودها:** لا تراعي انشغال النسخة. إذا تفاوتت مدة الطلبات كثيراً يكون `least_conn` أنسب.

**الإثبات:** 500 طلب متتالٍ إلى `/up`، نجحت كلها (`200`):

| العنوان | النسخة | عدد الطلبات |
|---|---|---|
| 172.20.0.11 | app1 | 167 |
| 172.20.0.10 | app2 | 167 |
| 172.20.0.13 | app3 | 166 |

## Test 500 request

Test Nginx -> Test 500 Request api 

open the Load Test -> functional -> set iteration 500 -> click on Start run 

you can show the logs of the app1 , app2 , app3 using this command in powershell of vs code 

docker compose logs -f app1 app2 app3

## 2. ثلاثة عمال يتقاسمون الطابور

**الفكرة:** `queue-worker-1..3` يقرؤون من الطابور نفسه `orders_queue`. كل مهمة يأخذها عامل واحد، والعامل المتفرغ يأخذ التالية.

**طريقة الإثبات:** :

 in postman use the api of update order status with 500 request

 then show the rabbitmq , mailpit and logs in powershell using this command :

 docker compose logs -f --since 1m queue-worker-1 queue-worker-2 queue-worker-3


## 3. الاستمرارية عند توقف نسخة

when you test the 500 request in postman , stop one form apps or from queue-workers then show the logs

## 4. المشاكل الخفية: ما يُحفظ محلياً داخل النسخة

ما تحفظه نسخة داخلها لا تراه النسخ الأخرى. المشكلة لا تظهر على جهاز واحد لأن النسخ تشترك بمجلد المشروع.

| المشكلة | السبب | الإصلاح | الحالة |
|---|---|---|---|
| حد محاولات الدخول يتضاعف | `CACHE_STORE=file`: لكل نسخة عدّادها | `CACHE_STORE=redis` | يلزم إثبات قبل وبعد |
| التوكن الملغى قد يبقى مقبولاً | قائمة JWT السوداء في الـ cache | `CACHE_STORE=redis` | يلزم إثبات قبل وبعد |
| صورة المنتج على نسخة واحدة | `store('products', 'public')` تخزين محلي | تخزين مشترك (volume أو S3/MinIO) | لم يُصلح بعد |

**لمحاكاة خوادم منفصلة** أثناء الإثبات فقط، أضف إلى كل من `app1..3` إن لم تكن موجودة بس أنا ضايفها:
```yaml
    tmpfs:
      - /var/www/html/storage/framework/cache/data:mode=1777
```

## 5. مشكلة التشغيل التي أصلحناها

| المشكلة | السبب | الإصلاح |
|---|---|---|
| العمال يتوقفون: `vendor/autoload.php` مفقود | يبدؤون قبل تثبيت الحزم | خدمة `vendor-init` تثبتها أولاً |
| `vendor-init` لا يستطيع الكتابة | الصورة تعمل بـ `www-data` | `user: root` لهذه الخدمة فقط |
| `The environment file is invalid` | سطر مكسور في `.env` | تصحيح `MAIL_HOST=mailpit` |

ظهور `vendor-init` بحالة `Exited (0)` **طبيعي**، فهي تعمل مرة ثم تنتهي.

<a id="setup"></a>
## 6. التثبيت على جهاز جديد (للفرونت)

**المتطلبات:** Docker Desktop (يعمل) وGit.

### 1) تنزيل المشروع
```powershell
git clone <REPOSITORY_URL>
cd Distributed-Real-Time-E-Commerce-Platform
```
ملفات Docker تأتي مع المستودع: `docker-compose.yml` و`docker/` و`services/warehouse/`.

### 2) ملف البيئة
```powershell
Copy-Item .env.example .env
```
تأكد من هذه القيم، وضع قيم Pusher التي تصلك على الخاص:
```env
APP_KEY=
JWT_SECRET=
CACHE_STORE=redis
SESSION_DRIVER=redis
REDIS_HOST=redis
DB_CONNECTION=pgsql
DB_HOST=postgres
DB_REPLICA_HOST=postgres-replica
DB_DATABASE=ecommerce
DB_USERNAME=postgres
DB_PASSWORD=postgres
QUEUE_CONNECTION=rabbitmq
RABBITMQ_HOST=rabbitmq
RABBITMQ_USER=guest
RABBITMQ_PASSWORD=guest
RABBITMQ_QUEUE=orders_queue
MAIL_HOST=mailpit
MAIL_PORT=1025
BROADCAST_CONNECTION=pusher
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=
```

### 3) البناء (المرة الأولى فقط، وقد يطول بسبب gRPC)
```powershell
docker compose build app1 warehouse
```

### 4) التشغيل
```powershell
docker compose up -d
docker compose ps -a
```
أول تشغيل يثبت حزم PHP، فانتظر حتى تصبح `vendor-init` بحالة `Exited (0)`.

### 5) المفاتيح وقاعدة البيانات (المرة الأولى فقط)
```powershell
docker compose exec app1 php artisan key:generate
docker compose exec app1 php artisan jwt:secret
docker compose exec app1 php artisan migrate
docker compose exec app1 php artisan storage:link
docker compose restart app1 app2 app3 queue-worker-1 queue-worker-2 queue-worker-3
```

### 6) التحقق
```powershell
curl.exe -i http://localhost:8000/up
docker compose logs --tail=20 postgres-replica
```
المطلوب `200 OK`. وإذا ظهر في سجل النسخة المتماثلة `no pg_hba.conf entry for replication connection`:
```powershell
docker compose exec postgres sh -c 'echo host replication postgres all scram-sha-256 >> $PGDATA/pg_hba.conf'
docker compose exec postgres psql -U postgres -c "SELECT pg_reload_conf();"
docker compose restart postgres-replica
```

### الاستخدام اليومي
```powershell
docker compose up -d      # تشغيل
docker compose down       # إيقاف دون حذف البيانات
```
- بعد تعديل `.env`: ‏`docker compose up -d --force-recreate app1 app2 app3 queue-worker-1 queue-worker-2 queue-worker-3`
- بعد `git pull` فيه تغيير بالكود: أعد تشغيل النسخ والعمال (`restart`).
- بعد تغيير `Dockerfile`: ‏`docker compose build app1`
- **لا تستخدم** `down -v` إلا إذا أردت حذف قاعدة البيانات.

## 7. ما يحتاجه الفرونت للربط

| العنصر | القيمة |
|---|---|
| عنوان الـ API | `http://localhost:8000` |
| Pusher | `PUSHER_APP_KEY` و`PUSHER_APP_CLUSTER` فقط |
| قناة الإدارة | `admin-orders`، الحدث `order.created` |
| قناة الطلب | `orders.{order_id}`، الحدث `order.status.updated` |

لا يوضع `PUSHER_APP_SECRET` ولا `JWT_SECRET` داخل كود الواجهة.
