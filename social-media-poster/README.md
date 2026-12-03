# ناشر تلقائي على منصات التواصل الاجتماعي

سير عمل في n8n يراقب مجلدًا على Google Drive، وفور إضافة ملف جديد إليه ينشره تلقائيًا على منصات التواصل الاجتماعي — فيديو أو صورة، وكل نوع يذهب إلى المنصات المناسبة له.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يراقب مجلدًا على Google Drive كل دقيقة، وفور إضافة ملف جديد ينزّله.
- عند إضافة فيديو: ينشره على فيسبوك ولينكدإن وX (تويتر) ويوتيوب وتيك توك.
- عند إضافة صورة: ينشرها على فيسبوك ولينكدإن وX وإنستجرام (منشور وريلز).

## كيف يعمل

1. **المراقبة:** عقدة Google Drive Trigger تراقب المجلد كل دقيقة، وتُفعَّل عند إضافة ملف جديد (حدث fileCreated).
2. **التنزيل:** عقدة Google Drive Download تنزّل الملف.
3. **الفحص:** عقدة Is Video? تفحص نوع الملف (هل يحتوي mimeType على كلمة video أم لا).
4. **الفيديو:** يذهب في الوقت نفسه إلى عقدات Facebook وLinkedIn وX (Twitter) وYouTube وTikTok (HTTP).
5. **الصورة:** تذهب في الوقت نفسه إلى عقدات Facebook وLinkedIn وX (Twitter) وimage action وReel Action (إنستجرام).

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم.
- **حساب Google Drive:** اربط بيانات اعتماد Google Drive، وضع معرّف المجلد مكان `YOUR_GOOGLE_DRIVE_FOLDER_ID` في عقدة Google Drive Trigger (المجلد الأصلي: "Project Test").
- **بيانات اعتماد المنصات:** اربط بيانات اعتماد كل منصة (فيسبوك، ولينكدإن، وX، ويوتيوب، وتيك توك، وإنستجرام).
- **عقدات إنستجرام:** هذه العقدات من نوع مجتمعي (`@mookielianhd/n8n-nodes-instagram`) — يجب تثبيتها على الخادم قبل الاستيراد.

## ملاحظات

- عقدات المنصات في الملف فارغة من حيث المحتوى (التعليق والوصف) — يجب تعبئتها في كل عقدة قبل التشغيل وفقًا للمنصة.
- عقدة تيك توك عبارة عن مكالمة HTTP مباشرة إلى واجهة TikTok API — تحتاج توكنًا مصرّحًا به.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `PASpkdnOxTc4EzTK`)، نسخة 15 يوليو 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# Automatic Social Media Publisher

An n8n workflow that monitors a Google Drive folder, and as soon as a new file is added to it, publishes it automatically to social media platforms — video or image, each type going to the platforms suited to it.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Monitors a Google Drive folder every minute, and as soon as a new file is added, downloads it.
- When a video is added: it publishes it to Facebook, LinkedIn, X (Twitter), YouTube, and TikTok.
- When an image is added: it publishes it to Facebook, LinkedIn, X, and Instagram (post and Reels).

## How It Works

1. **Monitoring:** the Google Drive Trigger node monitors the folder every minute and fires when a new file is added (fileCreated event).
2. **Download:** the Google Drive Download node downloads the file.
3. **Check:** the Is Video? node checks the file type (whether the mimeType contains the word video).
4. **Video:** goes at the same time to the Facebook, LinkedIn, X (Twitter), YouTube, and TikTok (HTTP) nodes.
5. **Image:** goes at the same time to the Facebook, LinkedIn, X (Twitter), image action, and Reel Action (Instagram) nodes.

## Requirements

- **n8n** running on a server.
- **Google Drive account:** connect Google Drive credentials, and put the folder ID in place of `YOUR_GOOGLE_DRIVE_FOLDER_ID` in the Google Drive Trigger node (original folder: "Project Test").
- **Platform credentials:** connect the credentials of each platform (Facebook, LinkedIn, X, YouTube, TikTok, Instagram).
- **Instagram nodes:** these nodes are community nodes (`@mookielianhd/n8n-nodes-instagram`) — they must be installed on the server before importing.

## Notes

- The platform nodes in the file are empty in terms of content (caption and description) — fill them in each node before running, according to the platform.
- The TikTok node is a raw HTTP call to the TikTok API — it needs an authorized token.
- This file is exported from the workflow running on the server (ID `PASpkdnOxTc4EzTK`), version of 15 July 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
