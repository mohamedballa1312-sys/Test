# النشر على خادم سحابي — دليل خطوة بخطوة

| | |
|---|---|
| **الهدف** | رابط تجريبي يصل إليه فريقك، محمي بكلمة مرور و HTTPS، على خادم تملكونه |
| **المدة** | 15–20 دقيقة (أغلبها بناء الصورة وتنزيل نماذج OCR) |
| **يعمل مع** | أي مزوّد: Oracle Cloud، Hetzner، DigitalOcean، AWS Lightsail، Azure، Google Cloud، STC Cloud… |

> لماذا خادمكم وليس استضافة مجانية؟ النظام يعالج صور هويات (PDPL)، ويحتاج 4 أنوية و 8 GB لـ OCR العربي. الاستضافة المجانية لا توفر هذا ولا يصح وضع بيانات هويات عليها.

## 1. إنشاء الخادم (مرة واحدة)

في لوحة المزوّد أنشئ جهازاً افتراضياً بالمواصفات:

| البند | القيمة |
|---|---|
| نظام التشغيل | **Ubuntu 24.04 LTS** (أو 22.04) |
| المعالج / الذاكرة | **4 vCPU / 8 GB RAM** (الحد الأدنى 2 vCPU / 4 GB للتجربة) |
| القرص | 40 GB |
| المنطقة | الأقرب للسعودية (البحرين، الإمارات، أو أوروبا) |
| المنافذ المفتوحة (Security Group / Firewall) | **22, 80, 443** |
| الدخول | مفتاح SSH |

ستحصل على **عنوان IP عام**.

## 2. (اختياري لكن موصى به) نطاق للـ HTTPS

لو لديكم نطاق (مثل `iqama.company.com`): أضف سجل **A** يشير إلى IP الخادم قبل الخطوة 3. بدونه يعمل النظام على `http://IP` بلا تشفير — مقبول لتجربة قصيرة ببيانات غير حقيقية فقط.

## 3. التثبيت — أمر واحد

ادخل إلى الخادم:
```bash
ssh ubuntu@<IP>
```
ثم شغّل (ضع النطاق إن وُجد، أو اتركه فارغاً):
```bash
curl -fsSL https://raw.githubusercontent.com/mohamedballa1312-sys/Test/main/deploy/setup-server.sh | sudo bash -s -- iqama.company.com
```

بدون نطاق يرفض السكربت المتابعة (HTTPS إلزامي للطيار). لتجربة مؤقتة بلا تشفير فقط: `ALLOW_HTTP=1` قبل الأمر.

السكربت يقوم بـ: تثبيت Docker · ضبط الجدار الناري · جلب الكود · **توليد المفاتيح السرية وكلمة مرور الدخول** · تثبيت النسخ الاحتياطي الليلي · بناء وتشغيل الخدمات · طباعة الرابط وبيانات الدخول في النهاية:

```
 URL      : https://iqama.company.com
 Login    : admin  /  Xk3p9QwL2mTz
 API docs : /docs
```

### 3أ. إذا كان المستودع خاصاً (موصى به)

أمر `curl` أعلاه يعمل فقط والمستودع عام. بعد جعله خاصاً، امنح الخادم **مفتاح نشر للقراءة فقط** ثم شغّل السكربت من النسخة المحلية:

```bash
sudo ssh-keygen -t ed25519 -N "" -f /root/.ssh/id_ed25519 -C iqama-pilot
sudo cat /root/.ssh/id_ed25519.pub
```
انسخ المفتاح المطبوع إلى GitHub: المستودع ← **Settings → Deploy keys → Add deploy key** (اترك «Allow write access» غير مفعّل). ثم:
```bash
sudo ssh -o StrictHostKeyChecking=accept-new -T git@github.com   # رسالة ترحيب = المفتاح يعمل
sudo git clone git@github.com:mohamedballa1312-sys/Test.git /opt/iqama-screener
sudo bash /opt/iqama-screener/deploy/setup-server.sh iqama.company.com
```
التحديثات لاحقاً بـ `git pull` تعمل بالمفتاح نفسه.

## 4. أول استخدام
1. افتح الرابط وأدخل `admin` وكلمة المرور.
2. صفحة **Rules → Permit template**: ارفع نموذج Word لطلب التصريح.
3. صفحة **Upload**: أدخل الشركة الطالبة وبيانات المشروع، ارفع البطاقات، Process.
4. **Dashboard** → **Manual Review** → **Generate Word/PDF**.

## 5. التشغيل اليومي

```bash
cd /opt/iqama-screener
docker compose -f deploy/docker-compose.prod.yml logs -f          # المتابعة
docker compose -f deploy/docker-compose.prod.yml restart          # إعادة تشغيل
git pull && docker compose -f deploy/docker-compose.prod.yml up -d --build   # تحديث لنسخة أحدث
cat .ui_password                                                  # كلمة مرور الواجهة
```

| ماذا | أين |
|---|---|
| القواعد (المهن، الجنسيات، العتبات) | `/opt/iqama-screener/config/` — تُعدَّل من الواجهة أو مباشرة |
| قاعدة البيانات، الصور المشفّرة، نموذج Word | `/opt/iqama-screener/data/` — **انسخها احتياطياً** |
| المفاتيح السرية | `/opt/iqama-screener/.env` — **لا تُشارك ولا تُفقد** (فقدان `IQAMA_ENC_KEY` = فقدان البيانات المشفّرة) |

**النسخ الاحتياطي (P0-03):** ليلي تلقائياً الساعة 02:00 UTC إلى `backups/` مشفّراً. لنسخة خارج الخادم ضع `BACKUP_REMOTE` في `.env` (أي وجهة rclone: S3، Azure Blob، SFTP…). الاستعادة: `deploy/restore.sh <ملف>`. التفاصيل في `docs/07-runbook.md`.

**حفظ المفاتيح (P0-04):** انسخ `IQAMA_ENC_KEY` و`BACKUP_PASSPHRASE` من `.env` إلى مدير الأسرار لدى المزوّد وإلى نسخة مختومة لدى مسؤول ثانٍ. فقدان مفتاح التشفير = فقدان كل البيانات والنسخ الاحتياطية.

## 6. الأمان المطبَّق
- الواجهة والـ API كلاهما خلف **كلمة مرور** (Basic Auth في Caddy) + **مفتاح API** داخلي.
- **HTTPS تلقائي** (Let's Encrypt) عند وجود نطاق، يتجدد وحده.
- المنافذ الداخلية (8000، 8501) غير مكشوفة؛ فقط 80/443.
- البيانات الحساسة والصور **مشفّرة على القرص** (AES-256-GCM)، ولا شيء يغادر الخادم.
- تحويل PDF يعمل داخل الحاوية (LibreOffice مضمَّن).

## 7. استكشاف الأخطاء

| العرض | السبب / الحل |
|---|---|
| الصفحة لا تفتح بعد التثبيت مباشرة | البناء يستغرق 5–10 دقائق أول مرة. `docker compose ... logs -f api` |
| `502` من Caddy | الـ API ما زال يقلع أو ينزّل نماذج OCR. انتظر دقيقتين |
| HTTPS لا يعمل | سجل DNS لم ينتشر بعد، أو المنفذ 80/443 مغلق في لوحة المزوّد |
| بطء المعالجة (> 60 ث/بطاقة) | الخادم أصغر من 4 vCPU؛ أو خفّض `IQAMA_WORKERS` إلى 1 |
| نسيت كلمة المرور | `cat /opt/iqama-screener/.ui_password` |
| كلمة المرور الصحيحة مرفوضة (تثبيت قبل 2026-12-11) | أعد تشغيل `setup-server.sh`: يضع بصمة كلمة المرور بين علامتي اقتباس في `.env`، ثم `docker compose -f deploy/docker-compose.prod.yml --env-file .env up -d` |
| الـ API لا يقلع: `Permission denied` على `/srv/data` | `sudo chown -R 10001:10001 /opt/iqama-screener/data /opt/iqama-screener/config` (السكربت يفعلها تلقائياً) |
