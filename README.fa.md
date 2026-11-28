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
