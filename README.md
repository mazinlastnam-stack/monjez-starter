# Monjez — Starter Project

متجر صفحات هبوط منجز: واجهة عامة + لوحة إدارة + محرر JSON + Cloudflare Worker + D1.

## ما يعمل في هذه النسخة
- واجهة متجر عربية RTL تقرأ المنتجات من `data/products.json`.
- صفحات تفاصيل المنتج والخدمات.
- نموذج طلب يرسل الطلب إلى Worker.
- لوحة دخول للمدير والموظفين.
- إدارة المنتجات من لوحة التحكم.
- محرر JSON للملفات العامة المسموح بها.
- صلاحيات أساسية للأدوار: `owner`, `products`, `orders`, `support`.
- سجل نشاط أساسي.
- تخزين الطلبات والحسابات في D1 (وليس في ملفات JSON العامة).

## مهم قبل النشر
هذه نسخة تأسيسية قابلة للتشغيل محلياً بعد إعداد Worker وD1. لا تضع أسرار GitHub أو مفاتيح API في ملفات الواجهة.
لا تنشر لوحة الإدارة على أنها آمنة قبل إعداد `ADMIN_PASSWORD_HASH` و`SESSION_SECRET` وبيانات GitHub في Worker.
المدير الأول ينشأ بأمر إعداد آمن، ولا يوجد حساب افتراضي أو كلمة مرور ثابتة.

## 1) تشغيل الواجهة محلياً
يمكن فتح `index.html` مباشرة لمعاينة الواجهة، لكن وظائف الإدارة والطلبات تحتاج Worker.
للتشغيل المحلي الأفضل استخدام خادم ملفات ثابت، مثل إضافة Live Server في VS Code أو:
```bash
python -m http.server 8000
```
ثم افتح `http://localhost:8000`.

## 2) إعداد Cloudflare Worker
تحتاج حساب Cloudflare مجاني، وGitHub repository خاص أو عام لملفات المشروع.

داخل مجلد `worker`:
```bash
npm install
npx wrangler d1 create monjez-db
```
انسخ `database_id` إلى `worker/wrangler.toml`، ثم:
```bash
npx wrangler d1 execute monjez-db --file=./schema.sql
```

أنشئ الأسرار:
```bash
npx wrangler secret put SESSION_SECRET
npx wrangler secret put OWNER_PASSWORD
npx wrangler secret put GITHUB_TOKEN
```
- `SESSION_SECRET`: قيمة عشوائية طويلة.
- `OWNER_PASSWORD`: كلمة مرور قوية مؤقتة لإنشاء المدير الأول. بعد إنشاء المدير احذف هذا السر أو غيّره.
- `GITHUB_TOKEN`: رمز GitHub بصلاحية Contents: Read and write على المستودع المحدد فقط.

اضبط متغيرات `wrangler.toml`: `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_BRANCH`.
ثم انشر:
```bash
npx wrangler deploy
```

## 3) إنشاء المدير الأول
بعد النشر نفّذ مرة واحدة:
```bash
curl -X POST https://YOUR-WORKER.workers.dev/api/setup \
  -H "Content-Type: application/json" \
  -d '{"username":"owner","name":"مدير منجز"}'
```
يستخدم Worker قيمة `OWNER_PASSWORD` السرية لإنشاء حساب المدير. بعد نجاح العملية، أزل سر `OWNER_PASSWORD` من إعدادات Worker.
لا تكرر أمر الإعداد؛ endpoint يتوقف بعد وجود حساب مدير.

## 4) ربط الواجهة بالـ Worker
افتح `assets/js/config.js` وضع عنوان Worker في `API_BASE`:
```js
window.MONJEZ_CONFIG = { API_BASE: "https://YOUR-WORKER.workers.dev" };
```
ويمكن إبقاءه فارغاً لمعاينة الواجهة فقط.

## 5) رفع الواجهة
ارفع محتويات مجلد المشروع إلى GitHub repository، وفعل GitHub Pages من Settings → Pages → Deploy from a branch.
ملاحظة: لو كان اسم المستودع ليس `username.github.io` فقد تحتاج ضبط `base` أو استخدام نطاق مخصص. هذه النسخة تستخدم مسارات نسبية للملفات المحلية.

## 6) إدارة ملفات JSON
محرر JSON في لوحة الإدارة يحرر ملفات البيانات العامة التالية فقط:
- `products.json`
- `categories.json`
- `services.json`
- `settings.json`
- `navigation.json`

الطلبات والعملاء وحسابات الموظفين محفوظة في D1 الخاص، ولا يمكن تحريرها كملفات عامة؛ لحماية بيانات العملاء.
تحديث JSON يكتب الملف في GitHub عبر Worker، ثم تظهر التغييرات في الواجهة بعد إعادة تحميل البيانات.

## 7) الموظفون والصلاحيات
المدير ينشئ الموظفين من لوحة التحكم ويحدد دورهم:
- `products`: إدارة المنتجات وتحرير JSON المنتجات فقط.
- `orders`: مشاهدة الطلبات وتحديث حالتها.
- `support`: مشاهدة الطلبات والعملاء للمتابعة.
- `owner`: المدير الرئيسي، لا ينشأ من شاشة الموظفين.

## حدود النسخة
- لا توجد بوابة دفع إلكترونية؛ الدفع يدوي عبر بنكك والتحقق من التحويل خارج النظام.
- لا ترفع ملفات العملاء أو إيصالات الدفع إلى مستودع عام.
- الطلبات تحفظ في D1. لا تعتبر هذه النسخة نظاماً محاسبياً أو نظام دفع.
- أضف HTTPS دائماً، وفعّل حماية حساب GitHub وCloudflare بالمصادقة الثنائية.


## خدمة شحن الألعاب
أضيفت صفحة `games.html` للعبتين Free Fire وPUBG Mobile. الطلبات تُرسل إلى واجهة الطلبات الحالية بنوع `game_topup`، وتُحفظ تفاصيل اللعبة ومعرّف اللاعب والباقة في حقل التفاصيل. قائمة الألعاب موجودة في `data/games.json` ويمكن للمدير تحريرها من محرر JSON بعد نشر الـ Worker. لم تُضف أسعار أو باقات افتراضية لأن الأسعار والباقات يجب تأكيدها قبل عرضها للعملاء. لا تطلب من العميل كلمة مرور اللعبة أو رمز التحقق.
