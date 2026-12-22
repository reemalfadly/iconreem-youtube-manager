# iconreem-youtube-manager

مدير قناة يوتيوب بالعربي داخل Claude Code. تكتب **«دير قناتي»** فيقولك وين وصلت، وشنو الجاي، ويمشيك خطوة خطوة: الفكرة، السكربت، العنوان، الغلاف، الوصف، الشورت.

**ما ينشر ولا يرفع ولا يرد على أحد بدون موافقتك.**

## التنصيب

هذا السكيل يوزّع الشغل على سكيلات من حزمتين مفتوحتين (MIT). نصّبها أول:

1. [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) كاملة.
2. من [pedrambuilds/youtube-agent-skill](https://github.com/pedrambuilds/youtube-agent-skill) هذي بس: `yt-hook` و`yt-ideas` و`yt-reply` و`yt-stats` و`yt-thumb` و`yt-title` و`yt-human`. الباقي أسماؤها مثل الحزمة الأولى.

بعدها الصق رابط هالمستودع بـ Claude Code وقل:

```
ثبّت هالسكيل
```

أو انسخ `SKILL.md` إلى `~/.claude/skills/iconreem-youtube-manager/`.

## الاستخدام

افتح محادثة يديدة واكتب: `دير قناتي`

أول مرة يسألك عن قناتك ويحفظها عندك بجهازك.

## للعلم
- السكربتات والعناوين تقدر تطلبها بالعربي. أدوات التقييم الآلي بالحزمتين إنجليزية.
- قراءة أرقام Studio والتعليقات تحتاج Claude in Chrome.

من [iconreem](https://iconreem.com).
