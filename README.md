# Uptime Kuma + AutoKuma — مشروع المراقبة

مشروع مراقبة (Monitoring as Code) مبني على **Uptime Kuma** و**AutoKuma**، بحيث كل قواعد المراقبة مكتوبة كملفات كود بدل ما تُضاف يدويًا من الواجهة.

---

## الهيكل العام

```
/opt/uptime-kuma/
├── docker-compose.yml          ← تعريف الخدمتين (uptime-kuma + autokuma)
├── .env                        ← بيانات الدخول (Username/Password) + إعدادات قابلة للتغيير
├── set-password-from-env.sh    ← سكربت يزامن حساب الدخول الحقيقي مع .env
├── data/
│   ├── uptime-kuma/              ← بيانات الحساب + المراقبات + السجل التاريخي (Bind Mount)
│   └── autokuma/                 ← بيانات autokuma الداخلية (Bind Mount)
└── monitors.config/
    └── loki-monitors.json      ← تعريف Tags + Groups + Monitors فعليًا
```

---

## المبادئ الأساسية

### 1. لا Volumes داخلية — Bind Mounts فقط
البيانات (`data/uptime-kuma`, `data/autokuma`) هي **مجلدات عادية على القرص**، مو Docker Volumes مُدارة داخليًا. الفايدة:
- تقدر تشوفها، تنسخها، تضغطها زي أي ملف عادي
- محمية تلقائيًا من `docker compose down -v` (لأنه ما فيه `volumes:` معرّفة أصلًا بالملف ليحذفها)
- لو نسخت `/opt/uptime-kuma/` كامل لسيرفر ثاني، البيانات تجيك معها فورًا بدون أي خطوة إضافية

### 2. الشبكات (`external: true`)
الخدمات المراقَبة (Grafana, Loki, OpenSearch...) موجودة على شبكات Docker أنشأتها مشاريع أخرى (`loki-stack`, `opensearch-stack`). عشان uptime-kuma يقدر "يشوفها" ويفحصها، ينضم لنفس الشبكة عبر `external: true` — وهذا **إعداد شبكة فقط**، ما له علاقة بموضوع البيانات.

> ⚠️ لو نقلت المشروع لسيرفر ما فيه هالشبكات بنفس الاسم، لازم تحذف قسم `networks:` أو تعدّله ليطابق شبكات السيرفر الجديد.

### 3. كل شي قابل للتعديل من `.env`
`docker-compose.yml` ما فيه أي قيمة مكتوبة صريحة (Hardcoded) — البورت، الصورة، المسارات، بيانات الدخول، كلها من `.env`.

---

## بيانات الدخول — كيف تُدار

فيه **مصدرين منفصلين** لازم يتطابقوا دايمًا:

| المصدر | وش فيه | مين يقرأه |
|---|---|---|
| `.env` | `KUMA_USERNAME`, `KUMA_PASSWORD` (نص واضح) | autokuma (للاتصال بـ API) |
| `data/uptime-kuma/kuma.db` | نفس البيانات لكن الباسورد **مشفّر (bcrypt hash)** | Uptime Kuma نفسه (لتسجيل الدخول من المتصفح) |

### ⚠️ حقيقة تقنية مهمة
Uptime Kuma **رسميًا ما يدعم** تعيين حساب الدخول الأول من Environment Variable (هذا مطلب Feature Request مفتوح من سنين على مستودع المشروع الرسمي، لسا ما تم تطويره). أول حساب لازم يُنشأ من واجهة المتصفح.

### الحل: `set-password-from-env.sh`
سكربت يحقن قيم `.env` **مباشرة** داخل قاعدة البيانات (`kuma.db`) عن طريق:
1. توليد Hash للباسورد باستخدام نفس مكتبة `bcryptjs` الموجودة داخل حاوية uptime-kuma نفسها
2. تنفيذ أمر `UPDATE` مباشر على جدول `user` بقاعدة بيانات SQLite

هذي طريقة **غير رسمية** (Uptime Kuma ما يوثقها كميزة معتمدة)، لكنها موثقة ومجرّبة من مطورين كُثر، وتعمل بشكل موثوق طالما بنية قاعدة البيانات ومكتبة bcryptjs ما تغيّرت بنسخ Uptime Kuma المستقبلية.

---

## سيناريوهات النقل لسيرفر آخر

### أ) نفس الحساب والمراقبات (نسخة طبق الأصل)
انقل المجلد كامل (`docker-compose.yml` + `.env` + `data/` + `monitors.config/`)، شغّل `docker compose up -d`. يشتغل فورًا بنفس كل شي.

### ب) نفس المراقبات، بس حساب دخول مختلف
1. انقل كل شي **بما فيه** `data/` (عشان تحتفظ بالمراقبات والتاريخ)
2. عدّل `.env` بالسيرفر الجديد بقيم جديدة:
   ```env
   KUMA_USERNAME=admin
   KUMA_PASSWORD=باسورد_جديد_مختلف
   ```
3. شغّل:
   ```bash
   docker compose up -d
   ./set-password-from-env.sh
   docker compose restart
   ```

### ج) نسخة مستقلة كليًا (بدون بيانات قديمة)
انقل الكود بس (`docker-compose.yml` + `.env` + `monitors.config/`)، **بدون** `data/`. أول تشغيل يُنشئ مجلد بيانات فاضي، وتسوي حساب أدمن جديد من المتصفح.

---

## بنية ملفات المراقبة (`monitors.config/*.json`)

كل ملف عبارة عن **قائمة (Array)**، كل عنصر فيها مراقبة أو Tag أو Group مستقل:

```json
[
  { "type": "tag", "name": "Environment", "color": "#00CED1" },
  { "type": "group", "name": "Loki Stack" },
  {
    "type": "http",
    "name": "Grafana Dashboard",
    "url": "http://grafana:3000",
    "interval": 60, "timeout": 10, "max_retries": 3, "retry_interval": 30,
    "parent_name": "loki-monitors[1]",
    "tag_names": [{ "name": "loki-monitors[0]", "value": "development" }]
  }
]
```

### قواعد مهمة
- كل عنصر ياخذ رقم تلقائي حسب ترتيبه بالقائمة: `اسم_الملف[0]`, `[1]`, `[2]`...
- **Tags** لازم تُعرّف كعنصر مستقل أول قبل أي مراقبة تستخدمها (نفس مبدأ Notifications و Docker Host)
- أي إضافة جديدة لازم تكون **بآخر القائمة** — الإضافة بالمنتصف تكسر كل الأرقام (وبالتالي الروابط) اللي بعدها

---

## ملاحظة عن الـ Logs
`autokuma` يطبع رسالة بس أول مرة يسوي تغيير فعلي (إنشاء/تعديل مراقبة). لو كل شي متزامن ومطابق، يسكت تمامًا — هذا طبيعي ومعناه "كل شي تمام"، مو خلل.
