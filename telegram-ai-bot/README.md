# بوت تيليجرام بالذكاء الاصطناعي — مساعد قاعدة بيانات

سير عمل في n8n يشغّل بوت تيليجرام يفهم الكلام المكتوب والصوتي، ويساعد في تسجيل بيانات العملاء والمبيعات والبحث فيها في Google Sheets، ويرد على العميل باللهجة المصرية.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يستقبل رسائل تيليجرام — نصًا مكتوبًا أو رسالة صوتية — ويفرّق بينهما تلقائيًا.
- الرسالة الصوتية: يجلب ملف الصوت من تيليجرام، ويرفعه إلى AssemblyAI، ويحوّله إلى نص، ثم يرسل النص إلى الوكيل.
- وكيل الذكاء الاصطناعي (Groq، النموذج llama-3.3-70b-versatile) يحدد نية العميل: عند السؤال عن بيانات موجودة يبحث في الشيت، وعند طلب تسجيل بيانات جديدة يضيف صفًا جديدًا (اسم العميل، والمنتج، والسعر، والكمية، والملاحظات).
- يتذكر المحادثة مع كل عميل — الذاكرة مرتبطة برقم المستخدم على تيليجرام.
- يجيب كذلك عن أسئلة أسعار الذهب، وعن المشكلات الحياتية بنصائح عملية — دون استدعاء أدوات الشيت في هذه الحالات.
- يصل الرد إلى العميل على تيليجرام بصيغة HTML.

## كيف يعمل

1. **الاستقبال:** عقدة On Massage تستقبل رسالة تيليجرام.
2. **التفريق:** عقدة Switch توجّه الرسالة: النص المكتوب يذهب إلى الوكيل مباشرة، والرسالة الصوتية تذهب إلى مسار التحويل إلى نص.
3. **تحويل الصوت إلى نص:** عقدة Get a file تجلب ملف الصوت من تيليجرام، وعقدة Upload a file ترفعه إلى AssemblyAI، وعقدة Create a transcription تبدأ التحويل، وعقدة Wait تنتظر، وعقدة Get a transcription تجلب النص — ويصل النص إلى الوكيل.
4. **الوكيل:** عقدة AI Agent (Groq llama-3.3-70b-versatile) مع أداتين: "Get row(s) in sheet" للبحث في الشيت، و"add new data" لتسجيل صف جديد في شيت "سجل العمليات"، ومعها ذاكرة Simple Memory.
5. **الرد:** عقدة Send a text message ترسل رد الوكيل إلى العميل على تيليجرام.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم بنطاق عام (HTTPS).
- **توكن بوت تيليجرام:** اربط بيانات اعتماد Telegram.
- **مفتاح Groq API:** اربط بيانات اعتماد Groq.
- **مفتاح AssemblyAI:** اربط بيانات اعتماد AssemblyAI.
- **حساب Google Sheets:** اربط بيانات اعتماد Google Sheets، وضع معرّف الشيت مكان `YOUR_GOOGLE_SHEET_ID` في عقدتي أدوات الشيت (الشيت المستخدم: "سجل العمليات"، التبويب Sheet1).

## ملاحظات

- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `UyYqtGSepOw7KGfT`)، نسخة 18 يوليو 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.
- الرسائل الصوتية تحتاج دورة التحويل إلى نص (عقدة Wait) — عند تأخر AssemblyAI، ينتظر التنفيذ حتى يجهز النص.
- الوكيل يستدعي أداة واحدة فقط في كل تنفيذ، وفقًا للتعليمات الخاصة به.
- اسم عقدة الاستقبال في الملف الأصلي "On Massage" (خطأ إملائي من الأصل) — تُرك كما هو ليبقى الاستيراد مطابقًا لسير العمل الأصلي.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# Telegram AI Bot — Database Assistant

An n8n workflow that runs a Telegram bot which understands written and voice messages, helps record customer and sales data and search it in Google Sheets, and replies to the customer in Egyptian dialect.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Receives Telegram messages — written text or a voice message — and distinguishes between them automatically.
- Voice messages: it fetches the audio file from Telegram, uploads it to AssemblyAI, converts it to text, then sends the text to the agent.
- The AI agent (Groq, model llama-3.3-70b-versatile) determines the customer's intent: when asked about existing data it searches the sheet, and when asked to record new data it adds a new row (customer name, product, price, quantity, notes).
- It remembers the conversation with each customer — memory is linked to the Telegram user ID.
- It also answers gold price questions and everyday problems with practical advice — without calling the sheet tools in those cases.
- The reply reaches the customer on Telegram in HTML format.

## How It Works

1. **Receiving:** the On Massage node receives a Telegram message.
2. **Routing:** the Switch node routes the message: written text goes to the agent directly, and a voice message goes to the speech-to-text path.
3. **Speech to text:** the Get a file node fetches the audio file from Telegram, Upload a file uploads it to AssemblyAI, Create a transcription starts the conversion, Wait waits, and Get a transcription retrieves the text — and the text reaches the agent.
4. **The agent:** the AI Agent node (Groq llama-3.3-70b-versatile) has two tools: "Get row(s) in sheet" for searching the sheet, and "add new data" for recording a new row in the "سجل العمليات" (Operations Log) sheet, with Simple Memory.
5. **Reply:** the Send a text message node sends the agent's reply to the customer on Telegram.

## Requirements

- **n8n** running on a server with a public domain (HTTPS).
- **Telegram bot token:** connect Telegram credentials.
- **Groq API key:** connect Groq credentials.
- **AssemblyAI key:** connect AssemblyAI credentials.
- **Google Sheets account:** connect Google Sheets credentials, and put the sheet ID in place of `YOUR_GOOGLE_SHEET_ID` in both sheet tool nodes (sheet used: "سجل العمليات", tab Sheet1).

## Notes

- This file is exported from the workflow running on the server (ID `UyYqtGSepOw7KGfT`), version of 18 July 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.
- Voice messages need the speech-to-text cycle (the Wait node) — if AssemblyAI is slow, the execution waits until the text is ready.
- The agent calls only one tool per execution, according to its instructions.
- The receiving node's name in the original file is "On Massage" (a spelling error from the original) — it was left as is so the import stays identical to the original workflow.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
