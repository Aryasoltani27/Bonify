# Bonify

این مخزن شامل بستهٔ پروژهٔ Bonify و تنظیمات انتشار رابط کاربری روی GitHub Pages است.

## انتشار رابط کاربری

فایل اصلی پروژه در این مخزن نگهداری می‌شود:

- `bonify-attendance-deploy2.zip`

Workflow موجود در `.github/workflows/pages.yml` با هر تغییر در ZIP یا خود Workflow:
1. بسته را استخراج می‌کند.
2. تست‌های پروژه را با Node.js 22 اجرا می‌کند.
3. فایل `netlify-site/bonus-checker9.html` را به‌عنوان `index.html` آماده می‌کند.
4. در صورت موفقیت تست‌ها، سایت را روی GitHub Pages منتشر می‌کند.

### فعال‌سازی اولیه (فقط یک‌بار)

در GitHub وارد مسیر زیر شوید:

`Settings → Pages → Build and deployment → Source`

گزینهٔ **GitHub Actions** را انتخاب کنید.

سپس به تب **Actions** بروید و Workflow با نام **Build and deploy Bonify** را با گزینهٔ **Run workflow** روی شاخهٔ `main` اجرا کنید.

آدرس سایت پس از انتشار موفق:

https://aryasoltani27.github.io/Bonify/

## نکتهٔ معماری

GitHub Pages فقط رابط کاربری استاتیک را میزبانی می‌کند. دیتابیس، احراز هویت، ذخیره‌سازی و پردازش سمت سرور همچنان به Backend فعلی Supabase وابسته‌اند. Edge Function با نام `attendance-process` باید جداگانه در Supabase مستقر باشد.

کلیدهای محرمانه، به‌ویژه `service_role`، نباید در فایل‌های سمت کاربر یا مخزن عمومی قرار بگیرند.
