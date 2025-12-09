JOUW TAXI OS 26 – SaaS Multi-Company Edition

هذا المشروع عبارة عن Mono-Repo واحد يحتوي على:
- Backend (Node.js + Express + PostgreSQL)
- Frontend (React + Vite) مع واجهة عداد OS 26 الأصلية
- تصميم SaaS حقيقي يدعم عدة شركات وسائقين ورحلات في قاعدة بيانات واحدة (multi-tenant).

=============================
1) محتويات المشروع
=============================

الجذر:
- package.json      ← سكربت dev لتشغيل backend + frontend معاً
- server.js         ← نقطة الدخول للـ Backend
- db.js             ← اتصال PostgreSQL
- middleware/auth.js← JWT Auth
- routes/           ← جميع REST APIs
- schema.sql        ← تعريف جداول PostgreSQL
- .env.example      ← نموذج إعدادات البيئة
- README-SaaS.txt   ← هذا الملف

frontend:
- client/
  - package.json
  - vite.config.mjs
  - index.html
  - src/
    - main.jsx      ← يختار DriverApp أو AdminApp حسب المسار
    - App.jsx       ← يوجّه /admin إلى AdminApp وباقي المسارات إلى DriverApp
    - DriverApp.jsx ← شاشة تسجيل دخول السائق + تشغيل عداد OS 26
    - AdminApp.jsx  ← شاشة تسجيل دخول المدير + لوحة تحكم بسيطة (قائمة رحلات)
    - Taximeter.jsx ← كود واجهة العداد الأصلي (OS 26 UI)
    - index.css     ← ستايلات Tailwind/CSS الخاصة بالواجهة

=============================
2) تشغيل المشروع محلياً
=============================

1) إنشاء قاعدة بيانات PostgreSQL فارغة، مثلاً:
   - اسم القاعدة: jouw_taxi_os_26
   - المستخدم: postgres
   - كلمة المرور: example

2) استيراد الجداول:
   - من سطر الأوامر:
     psql postgresql://user:password@localhost:5432/jouw_taxi_os_26 -f schema.sql

3) إنشاء ملف .env في الجذر (نسخ من .env.example وتعديل القيم):
   DATABASE_URL=postgres://user:password@localhost:5432/jouw_taxi_os_26
   JWT_SECRET=ضع_سراً_قوياً_هنا

4) تثبيت الحزم:
   npm install

   هذا الأمر سيقوم أيضاً بتثبيت حزم الواجهة داخل client/ تلقائياً (postinstall).

5) تشغيل النظام في وضع التطوير:
   npm run dev

   - الـ Backend يعمل على: http://localhost:3001
   - الـ Frontend يعمل على: http://localhost:5173 (افتراضياً من Vite)

   للدخول:
   - واجهة السائق:  http://localhost:5173/
   - واجهة الـ Admin: http://localhost:5173/admin

=============================
3) إنشاء أول شركة + مدير
=============================

لا يوجد مستخدمون افتراضيون. تحتاج أولاً إلى إنشاء شركة جديدة + مدير (admin):

أرسل طلب HTTP (مثلاً عبر Postman أو REST Client):

POST http://localhost:3001/api/auth/register
Body (JSON):
{
  "companyName": "JOUW DRIVER",
  "kbo": "0799499833",
  "email": "info@jouwdriver.be",
  "password": "Admin123!",
  "name": "Jalal EZETDIN"
}

الرد يحتوي على:
- token  ← JWT
- user   ← بيانات المدير
- company← بيانات الشركة

بعد ذلك يمكنك:
- استخدام نفس email/password لتسجيل الدخول عبر واجهة /admin
- من الـ AdminDashboard لاحقاً توسّع (إضافة شاشات للمركبات والسائقين إلخ).

حالياً:
- سائق واحد يمكنك إنشاؤه عن طريق API:
  POST /api/users/create  (لم تُبنى بعد كواجهة GUI لكنها جاهزة في الـ backend من خلال الكود الذي ستضيفه لاحقاً)

=============================
4) واجهة السائق (DriverApp + Taximeter)
=============================

- عند زيارة http://localhost:5173/ سترى شاشة:
  "تسجيل دخول السائق"
- بعد الدخول بحساب role=driver:
  - يتم حفظ token في localStorage تحت المفاتيح:
    - jouw_os_token
    - jouw_os_driver
    - jouw_os_company
  - بعدها يتم عرض واجهة العداد الأصلية (Taximeter.jsx).

داخلياً:
- Taximeter.jsx ما زال يستخدم /api/chiron/send كما في النسخة السابقة.
- تم تعديل sendChironStatus ليضيف Header:
    Authorization: Bearer <token>
- الـ Backend يستعمل هذا الـ token لمعرفة:
  - الشركة (companyId)
  - السائق (userId)
- وعند إرسال أي رحلة إلى Chiron، يتم كذلك حفظ السجل في جدول trips داخل PostgreSQL.

=============================
5) واجهة الشركة (AdminApp)
=============================

- عند زيارة http://localhost:5173/admin سترى شاشة:
  "لوحة تحكم الشركة (Admin)" مع تسجيل الدخول.
- بعد الدخول بحساب role=admin:
  - يتم جلب:
    - /api/company/profile
    - /api/trips/list
  - تظهر قائمة بآخر الرحلات (ritnummer, driver, plate, price, chiron_status)

يمكنك تطوير لوحة التحكم لاحقاً لإدارة:
- المركبات: /api/vehicles/*
- السائقين: /api/users/*
- إعدادات Chiron: /api/company/chiron-credentials

=============================
6) ITSme Stub
=============================

تم إضافة مسارين تجريبياً:
- GET /api/oauth/itsme/login
- GET /api/oauth/itsme/callback

هذه المسارات لا تستخدم ITSme الحقيقي لكنها جاهزة لتوصيلها مستقبلاً
عند حصولك على بيانات التكامل الرسمية من ITSme.

=============================
7) ملاحظات مهمة
=============================

- كل شيء مبني ليكون Multi-Tenant:
  - كل users, vehicles, trips مربوطة بـ company_id
  - token JWT يحتوي (userId, companyId, role)
- واجهة العداد لم تتغير بصرياً، فقط تم ربطها بالـ Backend من خلال Header الـ Authorization.
- يمكنك الآن بيع اشتراكات:
  - كل شركة لها:
    - حساب Admin خاص
    - سائقين خاصين
    - رحلات محفوظة في قاعدة البيانات
    - مفاتيح Chiron الخاصة بها.

