# تذكير صباحي ومسائي بالبريد الإلكتروني

سير عمل صغير في n8n يرسل تذكيرًا بالبريد الإلكتروني في مواعيد مجدولة: يكتب Gemini نص التذكير، ويرسله Gmail.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- في موعد مجدول، يكتب Gemini (gemini-2.5-flash) نص تذكير الصباح والمساء.
- يرسل Gmail هذا النص في بريد بعنوان "تذكير الصباح والمساء".

## كيف يعمل

1. **الموعد:** عقدة Schedule Trigger تشغّل سير العمل في الموعد المحدد.
2. **الكتابة:** عقدة Message a model (Gemini) تكتب نص التذكير.
3. **الإرسال:** عقدة Send a message (Gmail) ترسل البريد.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم.
- **حساب Gmail:** اربط بيانات اعتماد Gmail، وضع البريد الذي سيستقبل مكان `YOUR_EMAIL` في عقدة الإرسال.
- **مفتاح Gemini API:** اربط بيانات اعتماد Google (Gemini).

## ملاحظات

- البريد المستقبل في الملف الأصلي هو بريد طارق نفسه — سير العمل مصمم لتذكير صاحبه، لا لإرسال رسائل إلى عملاء.
- قاعدة الجدولة في الملف عبارة عن قيمة افتراضية (interval: seconds) — يجب ضبط المواعيد الحقيقية (صباحًا ومساءً) في عقدة Schedule Trigger قبل التفعيل.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `N2EVyqcuIK2bWIru`)، نسخة 11 يوليو 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# Morning and Evening Email Reminder

A small n8n workflow that sends a reminder email on a schedule: Gemini writes the reminder text, and Gmail sends it.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- On a schedule, Gemini (gemini-2.5-flash) writes the morning and evening reminder text.
- Gmail sends that text in an email titled "تذكير الصباح والمساء" (Morning and Evening Reminder).

## How It Works

1. **Schedule:** the Schedule Trigger node runs the workflow at the set time.
2. **Writing:** the Message a model (Gemini) node writes the reminder text.
3. **Sending:** the Send a message (Gmail) node sends the email.

## Requirements

- **n8n** running on a server.
- **Gmail account:** connect Gmail credentials, and put the receiving email in place of `YOUR_EMAIL` in the send node.
- **Gemini API key:** connect Google (Gemini) credentials.

## Notes

- The receiving email in the original file is Tarek's own email — the workflow is designed to remind its owner, not to send messages to customers.
- The schedule rule in the file is a placeholder value (interval: seconds) — set the real times (morning and evening) in the Schedule Trigger node before activating.
- This file is exported from the workflow running on the server (ID `N2EVyqcuIK2bWIru`), version of 11 July 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
