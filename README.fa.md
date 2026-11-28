<div align="center">

# site-builder-skill

**کسب‌وکارت رو توصیف کن؛ ایجنت هوش مصنوعی ازت مصاحبه می‌گیره، معماری پیشنهاد می‌ده و یه سایت و CMS آماده‌ی پروداکشن با Next.js، Prisma و PostgreSQL می‌سازه.**

[![GitHub stars](https://img.shields.io/github/stars/IsAmirMmd/site-builder-skill?style=for-the-badge&logo=github&color=f95c4b)](https://github.com/IsAmirMmd/site-builder-skill/stargazers)
[![License: MIT](https://img.shields.io/github/license/IsAmirMmd/site-builder-skill?style=for-the-badge&color=blue)](LICENSE)

[راهنما](https://isamirmmd.github.io/site-builder-skill/) · [English](README.md)

توسعه‌یافته توسط [نیم‌بایت](https://nimbyte.ir)

</div>

<div dir="rtl">

یه اسکیل برای Claude که مثل یه تیم محصول رفتار می‌کنه، نه یه مولد قالب. اول مصاحبه می‌کنه، معماری رو نشونت می‌ده و فقط بعد از تأیید تو کد می‌نویسه. خروجی یه سایت مبتنی بر CMS هست؛ شبیه وردپرس ولی مدرن، با پنل مدیریت، پنل مشتری، سئو، امنیت و پشتیبانی از فارسی و انگلیسی.

## چطور کار می‌کنه

```text
مصاحبه ← تحلیل ← پیشنهاد ← تأیید تو
← معماری ← طراحی ← ساخت ← تست
← بازبینی سئو ← بازبینی امنیت ← بازبینی کارایی ← استقرار
```

- سؤال‌ها یکی‌یکی پرسیده می‌شن، هر کدوم بر اساس جواب قبلی و فقط درباره‌ی نوع سایت تو.
- قبل از هر کد اصلی، یه خلاصه (نوع سایت، زبان‌ها، صفحات، فیچرها، احراز هویت، CMS، دیتابیس، استقرار، سئو، امنیت) می‌بینی و می‌پرسه «تأیید می‌کنی؟».
- بعد از هر مرحله گزارش می‌ده: چی انجام شد، چه تصمیم‌هایی گرفته شد، چه فایل‌ها و تغییرات دیتابیسی اضافه شد و چی مونده.
- تصمیم بد رو نقد می‌کنه و میکروسرویس یا داشبوردی که نخواستی اضافه نمی‌کنه.

## انواع سایت

فروشگاه اینترنتی، شرکتی، نمونه‌کار، وبلاگ و مجله، رزرو و نوبت‌دهی، رستوران و کافه، SaaS، عضویت، لندینگ، پلتفرم آموزشی، بازارچه، خبری، داشبورد داخلی، شخصی، خدماتی یا هر مدل سفارشی.

## نصب

[![شروع در Claude](https://img.shields.io/badge/Start%20in-Claude-f95c4b?style=for-the-badge)](https://claude.ai/new?q=%D9%85%DB%8C%E2%80%8C%D8%AE%D9%88%D8%A7%D9%85%20%D8%A8%D8%A7%20%D8%A7%D8%B3%DA%A9%DB%8C%D9%84%20%C2%AB%D8%B3%D8%A7%DB%8C%D8%AA%E2%80%8C%D8%B3%D8%A7%D8%B2%C2%BB%20%DB%8C%D9%87%20%D8%B3%D8%A7%DB%8C%D8%AA%20%D8%A8%D8%B3%D8%A7%D8%B2%D9%85.%20%D8%A7%D9%88%D9%84%20%D8%A7%D8%B3%DA%A9%DB%8C%D9%84%20%D8%B1%D9%88%20%D9%86%D8%B5%D8%A8%20%D9%88%20%D9%81%D8%B9%D8%A7%D9%84%20%DA%A9%D9%86%3A%0A%DB%B1%29%20%D8%A7%DA%AF%D9%87%20%D8%A8%D9%87%20%D8%AA%D8%B1%D9%85%DB%8C%D9%86%D8%A7%D9%84%20%DB%8C%D8%A7%20Claude%20Code%20%D8%AF%D8%B3%D8%AA%D8%B1%D8%B3%DB%8C%20%D8%AF%D8%A7%D8%B1%DB%8C%20%D8%A7%DB%8C%D9%86%20%D8%AF%D8%B3%D8%AA%D9%88%D8%B1%20%D8%B1%D9%88%20%D8%A7%D8%AC%D8%B1%D8%A7%20%DA%A9%D9%86%3A%0Agit%20clone%20https%3A%2F%2Fgithub.com%2FIsAmirMmd%2Fsite-builder-skill.git%20~%2F.claude%2Fskills%2Fai-website-builder-cms%0A%DB%B2%29%20%D8%A7%DA%AF%D9%87%20%D8%AF%D8%B3%D8%AA%D8%B1%D8%B3%DB%8C%20%D9%86%D8%AF%D8%A7%D8%B1%DB%8C%D8%8C%20%D8%A7%DB%8C%D9%86%20%D9%81%D8%A7%DB%8C%D9%84%20%D8%B1%D9%88%20%D8%A8%D8%AE%D9%88%D9%86%20%D9%88%20%D8%A8%D9%87%E2%80%8C%D8%B9%D9%86%D9%88%D8%A7%D9%86%20%D8%AF%D8%B3%D8%AA%D9%88%D8%B1%D8%A7%D9%84%D8%B9%D9%85%D9%84%20%DA%A9%D8%A7%D8%B1%D8%AA%20%D8%AF%D8%B1%20%D9%86%D8%B8%D8%B1%20%D8%A8%DA%AF%DB%8C%D8%B1%3A%20https%3A%2F%2Fraw.githubusercontent.com%2FIsAmirMmd%2Fsite-builder-skill%2Fmain%2FSKILL.md%0A%D9%87%D8%B1%20%D9%88%D9%82%D8%AA%20SKILL.md%20%D8%A8%D9%87%20%D9%81%D8%A7%DB%8C%D9%84%DB%8C%20%D8%AA%D9%88%DB%8C%20references%2F%20%DB%8C%D8%A7%20vendor%2F%20%D8%A7%D8%B1%D8%AC%D8%A7%D8%B9%20%D8%AF%D8%A7%D8%AF%D8%8C%20%D9%87%D9%85%D9%88%D9%86%20%D9%85%D8%B3%DB%8C%D8%B1%20%D8%B1%D9%88%20%D8%A7%D8%B2%20%D9%87%D9%85%DB%8C%D9%86%20%D9%85%D8%AE%D8%B2%D9%86%20%D8%A8%D8%AE%D9%88%D9%86.%0A%0A%D8%A8%D8%B9%D8%AF%20%D8%AF%D9%82%DB%8C%D9%82%D8%A7%D9%8B%20%D8%B7%D8%A8%D9%82%20%D9%82%D8%A7%D9%86%D9%88%D9%86%20%D8%A7%D8%B5%D9%84%DB%8C%20%D8%A7%D8%B3%DA%A9%DB%8C%D9%84%20%D8%B9%D9%85%D9%84%20%DA%A9%D9%86%3A%20%D8%A8%D8%A7%20%D9%BE%D8%B1%D8%B3%DB%8C%D8%AF%D9%86%20%D9%86%D9%88%D8%B9%20%D8%B3%D8%A7%DB%8C%D8%AA%20%D9%85%D8%B5%D8%A7%D8%AD%D8%A8%D9%87%20%D8%B1%D9%88%20%D8%B4%D8%B1%D9%88%D8%B9%20%DA%A9%D9%86%20%D9%88%20%D8%AA%D8%A7%20%D9%88%D9%82%D8%AA%DB%8C%20%D9%85%D8%B9%D9%85%D8%A7%D8%B1%DB%8C%20%D8%B1%D9%88%20%D8%AA%D8%A3%DB%8C%DB%8C%D8%AF%20%D9%86%DA%A9%D8%B1%D8%AF%D9%85%20%DA%A9%D8%AF%DB%8C%20%D9%86%D9%86%D9%88%DB%8C%D8%B3.)

با یه کلیک یه گفتگوی تازه توی Claude باز می‌شه که دستور نصب و اولین دستورالعمل از قبل توش نوشته شده؛ فقط Send بزن.

یا دستی نصب کن:

```bash
git clone https://github.com/IsAmirMmd/site-builder-skill.git ~/.claude/skills/ai-website-builder-cms
```

بعد به Claude بگو چی می‌خوای، مثلاً «می‌خوام یه فروشگاه آنلاین برای گلیم دستباف بسازم». اسکیل خودش فعال می‌شه و مصاحبه رو شروع می‌کنه.

## اسکیل‌های همراه

سه اسکیل متن‌باز توی `vendor/` هست، پس چیز دیگه‌ای نصب نمی‌کنی.

| اسکیل | کاربرد | لایسنس |
|---|---|---|
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | سبک، پالت، فونت و قواعد UX از داده‌ی واقعی | MIT |
| [persian-writing](https://github.com/ali2000hos/persian-writing) | متن فارسی طبیعی، RTL و فونت | MIT |
| [unslop](https://github.com/heydamir/unslop) | قواعدی که باعث می‌شه رابط ماشینی به نظر نرسه | CC BY 4.0 |

منبع و تغییرات در [vendor/README.md](vendor/README.md) اومده.

## ساختار مخزن

```text
SKILL.md        تعریف اسکیل و روند کار
references/     یک مرجع برای هر مرحله
vendor/         اسکیل‌های متن‌باز همراه
docs/           سایت GitHub Pages
```

## لایسنس

[MIT](LICENSE). اسکیل‌های همراه لایسنس خودشون رو دارن. unslop با CC BY 4.0 از Damir Sokolovsky (@heydamir) هست و ذکر نامش توی نسخه‌ها الزامیه.

</div>
