# Distributed Real-Time E-Commerce Platform 🚀

منصة تجارة إلكترونية موزعة، تعالج الأعمال البطيئة في الخلفية وترسل التحديثات لحظياً، ومبنية باستخدام **Laravel** وتعمل بالكامل عبر **Docker**.

## الفكرة الأساسية

- يرسل العميل طلبه إلى **Nginx**، فيوزعه على إحدى ثلاث نسخ من التطبيق.
- تحفظ النسخة الطلب في **PostgreSQL** وترد بسرعة.
- الأعمال البطيئة (مثل البريد) تُوضع في طابور **RabbitMQ**.
- ثلاثة **عمال** يتقاسمون تنفيذ ما في الطابور.
- التحديثات اللحظية تصل إلى الواجهة عبر **Pusher**.

```
Client ──> Nginx ──> app1 / app2 / app3 ──> PostgreSQL, Redis
                            │       └─────> Warehouse (gRPC)
                            └─> RabbitMQ ──> queue-worker 1/2/3 ──> Mailpit / Pusher
```

## التقنيات

Laravel (PHP 8.3) · Nginx · PostgreSQL · Redis · RabbitMQ · gRPC · Pusher · Mailpit · Docker Compose

## شرح التاسكات

| التاسك | الموضوع | الملف |
|---|---|---|
| 4 | المعالجة غير المتزامنة والتحديثات اللحظية | [docs/task-04.md](readme-files/docs/task-04.md) |
| 5 | التوسع وتوزيع الأحمال | [docs/task-05-scalability.md](readme-files/docs/task-05-scalability.md) |

## التشغيل

خطوات التثبيت **الحالية** موجودة في [ملف التاسك 5](readme-files/docs/task-05-scalability.md#setup).

| الخدمة | الرابط |
|---|---|
| API | http://localhost:8000 |
| Mailpit | http://localhost:8025 |
| RabbitMQ (guest / guest) | http://localhost:15672 |

> ملف `.env` لا يُرفع إلى GitHub.
