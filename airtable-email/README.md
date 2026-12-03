# بريد تأكيد من Airtable

سير عمل في n8n يراقب جدول Airtable، وفور إضافة عميل جديد يرسل إليه بريد تأكيد مصمّمًا بصيغة HTML يخبره بأنه سُجّل في قائمة الانتظار.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يراقب جدول Airtable كل دقيقة، وفور إضافة صف جديد (حقل "Created on") يأخذ بيانات العميل (الاسم، والعمر، والهاتف، والبريد الإلكتروني).
- يصمّم Gemini (gemini-2.5-flash) بريدًا كاملًا بصيغة HTML بالإنجليزية: عنوان أخضر "You Have Been Successfully Added to the Waiting List"، وبطاقة تتضمن بيانات العميل، ورسالة تفيد بأنه سيتم التواصل معه عند توفر مكان.
- يرسل Gmail البريد إلى العميل على بريده الموجود في الجدول، ويكون العنوان "تم اشتراك العميل : <اسم العميل>".

## كيف يعمل

1. **المراقبة:** عقدة Airtable Trigger تراقب الجدول كل دقيقة، وتُفعَّل عند إضافة صف جديد (حقل Created on).
2. **التصميم:** عقدة Message a model (Gemini) تولّد كود HTML كاملًا للبريد من بيانات العميل — تصميم فاتح، وعنوان أخضر، وبطاقة بيانات بحدود حمراء خفيفة، وCSS مضمّن (inline) ليظهر بشكل صحيح في جميع برامج البريد.
3. **الإرسال:** عقدة Send a message (Gmail) ترسل البريد إلى العميل على البريد الموجود في الجدول.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم.
- **حساب Airtable:** اربط بيانات اعتماد Airtable (توكن)، وضع رابط القاعدة/الجدول/العرض مكان `YOUR_AIRTABLE_BASE_URL` في عقدة Airtable Trigger.
- **حساب Gmail:** اربط بيانات اعتماد Gmail.
- **مفتاح Gemini API:** اربط بيانات اعتماد Google (Gemini).

## ملاحظات

- **سير العمل هذا يعمل حاليًا على الخادم (active)** — وهو الوحيد من الستة الذي ما زال يعمل. النسخة المنشورة هنا مصدَّرة وهي متوقفة (`active: false`) مثل باقي الملفات؛ وعند استيرادها وتفعيلها سترسل رسائل بريد حقيقية إلى العملاء.
- يصل البريد إلى العميل من بريد طارق على Gmail.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `V6If0Me0ZGdJ3p7M`)، نسخة 16 يوليو 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# Confirmation Email from Airtable

An n8n workflow that monitors an Airtable table, and as soon as a new customer is added, sends them a confirmation email designed in HTML telling them they have been added to the waiting list.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Monitors an Airtable table every minute, and as soon as a new row is added ("Created on" field), it takes the customer's data (name, age, phone, email).
- Gemini (gemini-2.5-flash) designs a complete HTML email in English: a green heading "You Have Been Successfully Added to the Waiting List", a card with the customer's data, and a message that they will be contacted when a place becomes available.
- Gmail sends the email to the customer at the email in the table, with the subject "تم اشتراك العميل : <customer name>".

## How It Works

1. **Monitoring:** the Airtable Trigger node monitors the table every minute and fires when a new row is added (Created on field).
2. **Design:** the Message a model (Gemini) node generates the complete HTML code for the email from the customer's data — a light design, a green heading, a data card with light red borders, and inline CSS so it displays correctly in all email clients.
3. **Sending:** the Send a message (Gmail) node sends the email to the customer at the email in the table.

## Requirements

- **n8n** running on a server.
- **Airtable account:** connect Airtable credentials (token), and put the base/table/view URL in place of `YOUR_AIRTABLE_BASE_URL` in the Airtable Trigger node.
- **Gmail account:** connect Gmail credentials.
- **Gemini API key:** connect Google (Gemini) credentials.

## Notes

- **This workflow is currently running on the server (active)** — it is the only one of the six that is still running. The published copy here is exported while inactive (`active: false`) like the other files; if you import and activate it, it will send real emails to customers.
- The email reaches the customer from Tarek's Gmail address.
- This file is exported from the workflow running on the server (ID `V6If0Me0ZGdJ3p7M`), version of 16 July 2026, and all secrets in it are replaced with placeholders — fill them in before running.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
