<div dir="rtl">

# DeCadre Showcase — محلل الفيديو بالذكاء الاصطناعي والأوامر وتوثيق Remote MCP

[English](../README.md) | [Русский](README_ru.md) | [中文](README_zh.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Português (BR)](README_pt.md) | **العربية (RTL)**

[![DeCadre MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.aisflows/de-cadre/badges/score.svg)](https://glama.ai/mcp/connectors/com.aisflows/de-cadre) <a href="https://www.saashub.com/decadre-by-ais-flows"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" height="20" alt="DeCadre by AIS FLOWS — Approved on SaaSHub" /></a>

<p align="center">
  <img src="../assets/decadre-live-preview.webp" width="960" alt="معاينة DeCadre: أوامر ذكاء اصطناعي للصور والفيديو والصوت، وملف ألوان LUT ومشاريع جاهزة" />
</p>

خدمة سحابية مغلقة المصدر (SaaS). يضم هذا المستودع لقطات شاشة حقيقية من الواجهة، ومعاينة مختصرة برخصة CC0، وتوثيق ربط Remote MCP.

- **استوديو الويب (تجربة `Standard` مجانية بدون بطاقة):** <bdi dir="ltr">https://aisflows.com/decadre/</bdi>
- **الأسعار (باقات بدون اشتراك):** <bdi dir="ltr">https://aisflows.com/pricing.md</bdi>
- **نقطة Remote MCP:** <bdi dir="ltr">`https://aisflows.com/api/decadre/mcp`</bdi> *(تُفتح مدى الحياة مع باقة Studio $49)*

## ماذا يقدم DeCadre (حتى 3.5 دقيقة / 210 ثانية / 200 MB · 11 لغة)

1. **ميزة `Pro Deep` الرئيسية — حزمة `Frames + Prompts (.zip)` بنقرة واحدة:** كل إطارات المشاهد (`frames/B01…Bnn.jpg`) مع ملف `PROMPTS.md` موحّد يضم الأنواع الأربعة للأوامر (`Nano Banana / Seedream`، `Midjourney V9`، `Ref Swap @image1+@image2`، `Video Motion B02+`) وتعليمات التوليد المجمّع لـ ChatGPT أو وكلاء الذكاء الاصطناعي. داخل الحزمة الكاملة `workspace_bundle.zip` يوجد `01_FOR_AGENTS/PROMPTS.md` خفيف يشير إلى `story_frames/` دون تكرار الصور.
2. **أوامر الذكاء الاصطناعي (صور وفيديو وصوت):** `Nano Banana / Seedream`، `Midjourney V9`، `Ref Swap` (`Pro`)، `Seedance`، `Kling`، `Wan`، `Suno`، `Seed Audio 1.5`، `ElevenLabs`.
3. **الألوان والصوت والإيقاع ولوحة المشاهد:** إطارات متزامنة زمنياً (دون إعادة توزيع مقاطع MP4، ويُحذف الفيديو بعد التحليل)، ملف LUT ثلاثي الأبعاد `.cube` Rec.709 `33×33×33` ولوحة ألوان، قياس `LUFS` و`BPM` وشبكة الإيقاع وترجمات نظيفة.
4. **شاشة تصدير بعلامتي تبويب (8 مشاريع جاهزة):** `Standard · Base` (بدون أقفال: `CapCut` *［المشروع و`.cube` و`.srt` وبيانات الصوت؛ صور JPG تُحمّل من قسم الإطارات أو الأرشيف الكامل］*، `HyperFrames`، `Remotion`، `FFmpeg`) و`Pro · Remake & Studio` (`Frames + Prompts (.zip)` + `DaVinci Resolve`، `Premiere Pro`، `Final Cut Pro`، `Blender`).

## معاينة (*Sintel HD Trailer*, CC0)

- `52.2 ثانية` · `1920×1080` · `24 fps` · `9` مشاهد · `10` قطعات · `-12.8 LUFS` · `111.1 BPM` · `96` نبضة
- داخل [samples/sintel-hd-pro-ar/](../samples/sintel-hd-pro-ar/): لوحة المشاهد، لوحة الألوان، 3 إطارات معاينة، الترجمة، ومقتطف أمر للمشهد الأول. يتم توليد الحزم الكاملة داخل استوديو الويب.

## إعداد Remote MCP

<div dir="ltr">

```json
{
  "mcpServers": {
    "decadre": {
      "url": "https://aisflows.com/api/decadre/mcp",
      "headers": { "Authorization": "Bearer YOUR_DECADRE_MCP_TOKEN" }
    }
  }
}
```

</div>

> مكافأة GitHub: استخدم الرمز **`SHOWCASE2`** للحصول على **+2 رصيد إضافي** (متاح لـ 50 استخداماً).

</div>
