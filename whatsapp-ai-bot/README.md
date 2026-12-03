# بوت واتساب بالذكاء الاصطناعي

سير عمل في n8n يشغّل بوت واتساب يرد على أي سؤال باللغة التي كتب بها العميل — العربية المصرية أو الإنجليزية — ويتذكر آخر 7 رسائل في المحادثة.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يستقبل رسائل واتساب عبر WAHA.
- وكيل الذكاء الاصطناعي (Gemini) يرد بلغة العميل نفسها تمامًا: العربية تبقى عربية (وباللهجة المصرية عند الكتابة باللهجة المصرية)، والإنجليزية تبقى إنجليزية.
- يتذكر آخر 7 رسائل مع كل محادثة، فيأتي الرد في سياق الكلام.
- يصل الرد على واتساب من الجلسة نفسها التي وصلت منها الرسالة.

## كيف يعمل

1. **الاستقبال:** عقدة WAHA Trigger تستقبل رسالة واتساب.
2. **الوكيل:** عقدة AI Agent تجهّز الرد بنموذج Google Gemini (gemini-3.5-flash-lite)، ومعها ذاكرة Simple Memory مرتبطة برقم المحادثة.
3. **الإرسال:** عقدة Send a text message (WAHA) ترسل الرد إلى الرقم نفسه.

## ما يحتاجه للتشغيل

- **WAHA يعمل:** خادم WAHA عليه جلسة واتساب متصلة — ضع اسم الجلسة مكان `YOUR_WAHA_SESSION` في عقدة الإرسال، واربط بيانات اعتماد WAHA.
- **مفتاح Gemini API:** اربط بيانات اعتماد Google (Gemini).

## ملاحظات

- **سير العمل هذا يحتاج WAHA، وقد أُزيل WAHA من خادم أزور يوم 28 نوفمبر 2026** (بياناته ما زالت موجودة) — أي أن سير العمل لن يعمل حتى يعود WAHA إلى الخادم أو يُربط بمزوّد واتساب آخر.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `gpyQpjmtm2HcqQmF`)، نسخة 24 يوليو 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# WhatsApp AI Bot

An n8n workflow that runs a WhatsApp bot which answers any question in the language the customer wrote in — Egyptian Arabic or English — and remembers the last 7 messages in the conversation.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Receives WhatsApp messages through WAHA.
- The AI agent (Gemini) replies in the customer's own language exactly: Arabic stays Arabic (in Egyptian dialect when the customer writes in Egyptian dialect), and English stays English.
- It remembers the last 7 messages in each conversation, so replies stay in context.
- The reply is sent on WhatsApp from the same session the message came from.

## How It Works

1. **Receiving:** the WAHA Trigger node receives a WhatsApp message.
2. **The agent:** the AI Agent node prepares the reply with the Google Gemini model (gemini-3.5-flash-lite), with Simple Memory linked to the conversation ID.
3. **Sending:** the Send a text message (WAHA) node sends the reply to the same number.

## Requirements

- **WAHA running:** a WAHA server with a connected WhatsApp session — put the session name in place of `YOUR_WAHA_SESSION` in the send node, and connect WAHA credentials.
- **Gemini API key:** connect Google (Gemini) credentials.

## Notes

- **This workflow needs WAHA, and WAHA was removed from the Azure server on 28 November 2026** (its data is still kept) — so the workflow will not run until WAHA returns to the server or is connected to another WhatsApp provider.
- This file is exported from the workflow running on the server (ID `gpyQpjmtm2HcqQmF`), version of 24 July 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
