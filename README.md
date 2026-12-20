<div align="center">

<img src="https://app.panir.lol/media/branding/0/106de2d1.webp" alt="Panir.lol" width="80" />

# سیاست حریم خصوصی Panir.lol

سایت رسمی سیاست حریم خصوصی [Panir.lol](https://app.panir.lol) — ساخته‌شده با HTML، CSS و JavaScript خالص، بدون هیچ فریم‌ورک یا وابستگی سنگین.

[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://pages.cloudflare.com/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

</div>

---

## 📋 دربارهٔ پروژه

این ریپو شامل سورس کامل سایت **سیاست حریم خصوصی Panir.lol** است. سایت به‌صورت کاملاً استاتیک طراحی شده و مستقیماً روی **Cloudflare Pages** قابل استقرار است.

### ✨ ویژگی‌ها

- 🎨 **طراحی الهام‌گرفته از داکیومنت‌های Panir** — ظاهر تمیز و خوانا با پشتیبانی از تم تاریک/روشن
- 🌐 **راست‌چین کامل (RTL)** — بهینه‌سازی‌شده برای زبان فارسی
- 🔤 **فونت وزیرمتن** — بارگذاری از CDN رسمی
- 📱 **کاملاً واکنش‌گرا** — موبایل، تبلت و دسکتاپ
- ⚡ **بدون وابستگی** — HTML/CSS/JS خالص، بدون فریم‌ورک
- 🌙 **تم تاریک/روشن** — با ذخیره‌سازی در `localStorage`
- 📑 **فهرست کناری خودکار** — با اسکرول همگام (IntersectionObserver)
- 🚀 **آماده برای Cloudflare Pages** — استقرار در چند دقیقه

---

## 📁 ساختار پروژه
```
panir-privacy/
├── index.html # صفحهٔ اصلی سیاست حریم خصوصی
├── style.css # استایل‌ها (تم تاریک/روشن، RTL، واکنش‌گرا)
├── script.js # منطق تم، منوی موبایل و اسکرول خودکار
└── README.md # همین فایل
```


> **نکته:** لوگوها به‌صورت مستقیم از دامنهٔ `app.panir.lol` بارگذاری می‌شوند و نیازی به قرار دادن فایل محلی نیست.

---

## 🚀 استقرار روی Cloudflare Pages

### روش ۱ — اتصال به GitHub (پیشنهادی)

1. این ریپو را در GitHub قرار دهید.
2. وارد داشبورد [Cloudflare](https://dash.cloudflare.com/) شوید.
3. به بخش **Workers & Pages** بروید و **Create application** را بزنید.
4. گزینهٔ **Pages** → **Connect to Git** را انتخاب کنید.
5. ریپو را انتخاب کنید و در بخش **Set up builds and deployments**:
   - **Framework preset:** `None`
   - **Build command:** خالی بگذارید
   - **Build output directory:** `/` یا `.`
6. **Save and Deploy** را بزنید.

### روش ۲ — آپلود مستقیم (Direct Upload)

1. در Cloudflare Pages گزینهٔ **Direct Upload** را انتخاب کنید.
2. پوشهٔ پروژه را ZIP کنید و آپلود کنید.

### اتصال دامنهٔ اختصاصی

پس از استقرار، می‌توانید دامنهٔ `privacy.panir.lol` یا مشابه آن را از بخش **Custom domains** به پروژه متصل کنید.

---

## 🛠️ توسعهٔ محلی

برای مشاهدهٔ سایت روی سیستم خود، کافی است فایل `index.html` را در مرورگر باز کنید، یا از یک سرور محلی استفاده کنید:

```bash
# با Python
python3 -m http.server 8000

# یا با Node.js
npx serve
سپس در مرورگر به آدرس http://localhost:8000 بروید.
