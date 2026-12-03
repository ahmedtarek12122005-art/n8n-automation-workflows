# نشر صور على فيسبوك عبر Buffer

سير عمل في n8n يراقب مجلدًا على Google Drive، وفور إضافة صورة جديدة إليه يحلّلها بالذكاء الاصطناعي ويكتب تعليقًا تسويقيًا باللهجة المصرية، ثم ينشرها على صفحة فيسبوك عبر Buffer.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يراقب مجلد "n8n22" على Google Drive كل دقيقة، وفور إضافة ملف جديد ينزّله.
- يحلّل Gemini (gemini-2.5-flash) الصورة ويكتب تعليقًا تسويقيًا باللهجة المصرية: جملة افتتاحية تجذب الانتباه، ومميزات المنتج، ودعوة للشراء، ورموز تعبيرية، و5 هاشتاجات.
- ينشر Buffer الصورة مع التعليق على صفحة فيسبوك.

## كيف يعمل

1. **المراقبة:** عقدة Google Drive Trigger تراقب المجلد كل دقيقة، وتُفعَّل عند إضافة ملف جديد (حدث fileCreated).
2. **التنزيل:** عقدة Download file تنزّل الصورة.
3. **التحليل والكتابة:** عقدة Analyze an image (Gemini) تحلّل الصورة وتكتب التعليق جاهزًا للنشر مباشرة.
4. **النشر:** عقدة Create a post (Buffer) تنشر المنشور على صفحة فيسبوك، والصورة من رابط الملف على Drive.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم.
- **حساب Google Drive:** اربط بيانات اعتماد Google Drive، وضع معرّف المجلد مكان `YOUR_GOOGLE_DRIVE_FOLDER_ID` في عقدة Google Drive Trigger (المجلد الأصلي: "n8n22").
- **مفتاح Gemini API:** اربط بيانات اعتماد Google (Gemini).
- **حساب Buffer:** اربط بيانات اعتماد Buffer، وضع معرّف المنظمة مكان `YOUR_BUFFER_ORGANIZATION_ID` ومعرّف القناة مكان `YOUR_BUFFER_CHANNEL_ID` في عقدة Create a post.

## ملاحظات

- نوع الجدولة في عقدة Buffer مضبوط على "notification" — أي أن المنشور يُحفظ في Buffer كإشعار/تذكير للنشر وليس نشرًا تلقائيًا مباشرًا، وفقًا لإعدادات Buffer.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `3u96TD1b70tmq4fS`)، نسخة 20 سبتمبر 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# Facebook Image Publishing via Buffer

An n8n workflow that monitors a Google Drive folder, and as soon as a new image is added to it, analyzes it with AI and writes a marketing caption in Egyptian dialect, then publishes it to a Facebook page via Buffer.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Monitors the "n8n22" folder on Google Drive every minute, and as soon as a new file is added, downloads it.
- Gemini (gemini-2.5-flash) analyzes the image and writes a marketing caption in Egyptian dialect: an attention-grabbing opening line, product features, a call to buy, emojis, and 5 hashtags.
- Buffer publishes the image with the caption to a Facebook page.

## How It Works

1. **Monitoring:** the Google Drive Trigger node monitors the folder every minute and fires when a new file is added (fileCreated event).
2. **Download:** the Download file node downloads the image.
3. **Analysis and writing:** the Analyze an image (Gemini) node analyzes the image and writes the caption ready to publish.
4. **Publishing:** the Create a post (Buffer) node publishes the post to a Facebook page, with the image from the file's Drive link.

## Requirements

- **n8n** running on a server.
- **Google Drive account:** connect Google Drive credentials, and put the folder ID in place of `YOUR_GOOGLE_DRIVE_FOLDER_ID` in the Google Drive Trigger node (original folder: "n8n22").
- **Gemini API key:** connect Google (Gemini) credentials.
- **Buffer account:** connect Buffer credentials, and put the organization ID in place of `YOUR_BUFFER_ORGANIZATION_ID` and the channel ID in place of `YOUR_BUFFER_CHANNEL_ID` in the Create a post node.

## Notes

- The scheduling type in the Buffer node is set to "notification" — the post is saved in Buffer as a notification/reminder to publish, not as a direct automatic publish, according to Buffer's settings.
- This file is exported from the workflow running on the server (ID `3u96TD1b70tmq4fS`), version of 20 September 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
