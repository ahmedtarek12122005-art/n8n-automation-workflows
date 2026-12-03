# سير عمل n8n للأتمتة

مجموعة سير عمل n8n جاهزة للاستيراد: بوتات تيليجرام وواتساب بالذكاء الاصطناعي، ونشر تلقائي على منصات التواصل الاجتماعي، ورسائل بريد إلكتروني تلقائية.

## سير العمل

- [بوت تيليجرام بالذكاء الاصطناعي — مساعد قاعدة بيانات](telegram-ai-bot/) — بوت تيليجرام يفهم النص والصوت، ويسجّل بيانات العملاء والمبيعات ويبحث فيها في Google Sheets، ويجيب عن أسئلة أسعار الذهب (Groq + AssemblyAI).
- [بوت واتساب بالذكاء الاصطناعي](whatsapp-ai-bot/) — بوت واتساب يرد بلغة العميل نفسها (العربية المصرية أو الإنجليزية) مع ذاكرة لآخر 7 رسائل (WAHA + Gemini).
- [ناشر تلقائي على منصات التواصل الاجتماعي](social-media-poster/) — فور إضافة ملف جديد إلى مجلد Google Drive ينشره تلقائيًا: الفيديو على فيسبوك ولينكدإن وX ويوتيوب وتيك توك، والصورة على فيسبوك ولينكدإن وX وإنستجرام.
- [تذكير صباحي ومسائي بالبريد الإلكتروني](email-reminder/) — في موعد مجدول، يكتب Gemini نص التذكير ويرسله Gmail.
- [بريد تأكيد من Airtable](airtable-email/) — فور إضافة عميل جديد في Airtable، يصمّم Gemini بريدًا بصيغة HTML يؤكد تسجيله في قائمة الانتظار، ويرسله Gmail (يعمل حاليًا على الخادم).
- [نشر صور على فيسبوك عبر Buffer](buffer-poster/) — فور إضافة صورة جديدة إلى مجلد Google Drive، يحلّلها Gemini ويكتب تعليقًا تسويقيًا باللهجة المصرية، وينشرها Buffer على صفحة فيسبوك.

كل سير عمل في مجلد مستقل، يحتوي على `workflow.json` و`README.md` (شرح بالعربية والإنجليزية) و`diagram.png` (مخطط سير العمل).

## التشغيل

جميع الملفات مصدَّرة وهي متوقفة (`active: false`). بعد الاستيراد من محرر n8n (Workflows ← Import from File)، استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك (معرّفات الشيتات والمجلدات، وتوكنات المنصات، والبريد الإلكتروني)، ثم فعّل سير العمل.

سير عمل رز الخطاب (بوت تيليجرام وماسنجر، والطلبات، والمخزون) في مستودع منفصل: [elkhattab-n8n-workflows](https://github.com/ahmedtarek12122005-art/elkhattab-n8n-workflows).

---

# n8n Automation Workflows

A collection of ready-to-import n8n workflows: AI-powered Telegram and WhatsApp bots, automatic social-media publishing, and automated emails.

## The Workflows

- [Telegram AI Bot — Database Assistant](telegram-ai-bot/) — a Telegram bot that understands text and voice, records and searches customer and sales data in Google Sheets, and answers gold price questions (Groq + AssemblyAI).
- [WhatsApp AI Bot](whatsapp-ai-bot/) — a WhatsApp bot that replies in the customer's own language (Egyptian Arabic or English) with memory of the last 7 messages (WAHA + Gemini).
- [Automatic Social Media Publisher](social-media-poster/) — as soon as a new file is added to a Google Drive folder, it publishes it automatically: video to Facebook, LinkedIn, X, YouTube, and TikTok; images to Facebook, LinkedIn, X, and Instagram.
- [Morning and Evening Email Reminder](email-reminder/) — on a schedule, Gemini writes the reminder text and Gmail sends it.
- [Confirmation Email from Airtable](airtable-email/) — as soon as a new customer is added in Airtable, Gemini designs an HTML email confirming their place on the waiting list, and Gmail sends it (currently running on the server).
- [Facebook Image Publishing via Buffer](buffer-poster/) — as soon as a new image is added to a Google Drive folder, Gemini analyzes it and writes a marketing caption in Egyptian dialect, and Buffer publishes it to a Facebook page.

Each workflow is in its own folder, containing `workflow.json`, `README.md` (explained in Arabic and English), and `diagram.png` (workflow diagram).

## Running

All files are exported while inactive (`active: false`). After importing from the n8n editor (Workflows ← Import from File), replace every value starting with `YOUR_` with your real values (sheet and folder IDs, platform tokens, email addresses), then activate the workflow.

The ElKhattab Rice workflows (Telegram and Messenger bots, orders, inventory) are in a separate repository: [elkhattab-n8n-workflows](https://github.com/ahmedtarek12122005-art/elkhattab-n8n-workflows).
