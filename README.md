# Uptime Kuma + AutoKuma — مشروع المراقبة

مشروع مراقبة مبني على Uptime Kuma و AutoKuma، بحيث كل قواعد المراقبة مكتوبة كملفات كود بدل ما تُضاف يدويًا من الواجهة.

## الهيكل العام

- docker-compose.yml : تعريف الخدمتين
- .env : بيانات الدخول (مستثنى من Git)
- set-password-from-env.sh : سكربت يزامن حساب الدخول مع .env
- data/ : بيانات uptime-kuma و autokuma
- monitors.config/ : ملفات تعريف المراقبات

## المبادئ الأساسية

1. لا Volumes داخلية — Bind Mounts فقط. البيانات مجلدات عادية، محمية من down -v، تنتقل مع النسخ.
2. الشبكات external: true — uptime-kuma ينضم لشبكات موجودة مسبقًا (loki-stack, opensearch-stack).
3. كل شي من .env — بيانات الدخول والإعدادات تجي من .env مو مكتوبة صريحة.

## بيانات الدخول

- .env يحتوي KUMA_USERNAME و KUMA_PASSWORD نصيًا — يقرأه autokuma
- data/uptime-kuma/kuma.db يحتوي نفس البيانات لكن الباسورد مشفّر — يقرأه Uptime Kuma نفسه لتسجيل الدخول

Uptime Kuma رسميًا ما يدعم تعيين حساب الدخول من Environment Variable. الحل: سكربت set-password-from-env.sh يحقن قيم .env مباشرة بقاعدة البيانات.

بعد أي تعديل بـ .env:
docker compose up -d
./set-password-from-env.sh
docker compose restart

## سيناريوهات النقل لسيرفر آخر

- نفس الحساب: انقل كل شي بما فيه data/ و .env
- حساب مختلف: انقل كل شي بما فيه data/، عدّل .env بالسيرفر الجديد وشغّل السكربت
- نسخة مستقلة: انقل الكود بدون data/، سوّي حساب جديد من المتصفح

## بنية ملفات المراقبة

كل ملف قائمة Array، كل عنصر مراقبة أو Tag أو Group مستقل، ياخذ رقم حسب ترتيبه. Tags لازم تُعرّف أول قبل أي مراقبة تستخدمها. أي إضافة جديدة لازم تكون بآخر القائمة.

## ملاحظة عن الـ Logs

autokuma يطبع رسالة بس أول مرة يسوي تغيير فعلي. لو كل شي متزامن، يسكت تمامًا — هذا طبيعي.
