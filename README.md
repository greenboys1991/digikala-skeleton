# Digikala-like Shop Skeleton (Laravel + Vue)

این مخزن یک اسکلت پروژهٔ فروشگاهی بر پایه Laravel + Vue با قابلیت Theme Manager است.
**این یک پروژهٔ پایه است، شامل کد نمونه، مایگریشن‌ها و تم‌های نمونه — برای اجرا نیاز به نصب واقعی Laravel/Composer/Node دارید.**

## محتویات
- `app/Models/Setting.php` - مدل ساده برای ذخیره تنظیمات تم
- `app/Http/Middleware/LoadActiveTheme.php` - middleware برای share کردن تم فعال به view
- `routes/web.php` - نمونهٔ مسیرها
- `resources/views/layouts/app.blade.php` - لِی‌اوت پایه
- `resources/views/themes/digikala/*` - تم نمونه (header/footer/_head)
- `resources/js/Pages/Admin/ThemeManager.vue` - کامپوننت Vue برای پنل تغییر قالب
- `database/migrations/2025_01_01_000000_create_settings_table.php` - مایگریشن نمونه
- `.env.example` - قالب فایل محیط
- `README.md` - این فایل (راهنمای نصب)

## پیش‌نیازها
- PHP 8.1+
- Composer
- Node.js 16+
- MySQL / MariaDB
- (اختیاری) Redis, S3

## راه‌اندازی محلی (مراحل کلی)
1. ریپو را استخراج و وارد پوشه شو:
   ```bash
   unzip digikala-skeleton.zip
   cd digikala-skeleton
   ```
2. وابستگی‌های PHP را نصب کن:
   ```bash
   composer install
   ```
   > اگر `composer.json` placeholder‌ است، ایجاد پروژهٔ لاراول واقعی را انجام بده:
   > `composer create-project laravel/laravel .`
3. وابستگی‌های Node را نصب کن:
   ```bash
   npm install
   npm run dev
   ```
4. فایل `.env` را ایجاد کن (`cp .env.example .env`) و مقادیر DB و APP_KEY را تنظیم کن:
   ```bash
   php artisan key:generate
   php artisan migrate
   php artisan db:seed
   ```
5. سرور محلی:
   ```bash
   php artisan serve
   ```

## نحوهٔ تغییر تم از پنل
- در پنل ادمین مسیر `/admin/theme` وجود دارد؛ یا از طریق تنظیمات جدول `settings` کلید `site_theme` را تغییر بده.
- تم‌های آماده در `resources/views/themes/{themeName}` و assets در `public/themes/{themeName}` قرار دارند.

## نکات امنیتی
- اگر قابلیت ویرایش HTML از پنل فعال شد، حتماً اعتبارسنجی/صافی XSS انجام بده.
- مقادیر حساس در `.env` نگهداری شوند.

## ادامهٔ کار (می‌تونم انجام بدم)
- ایجاد repository واقعی روی GitHub/GitLab و پر کردن vendor, node_modules (یا ارائه instructions)
- افزودن یک Docker Compose برای راه‌اندازی یک کلیک (PHP+FPM, Nginx, MySQL, Redis)
- پیاده‌سازی کامل درگاه‌های پرداخت ایرانی (زرین‌پال/پی‌پینگ) و webhook listener

اگر می‌خواهی، من همین حالا یک ریپو کامل‌تر (با Docker Compose و فایل‌های کامل لاراول) آماده کنم — بگو "نسخهٔ داکر بساز" یا اگر همین فایل‌ها کافیه، روی "دانلود" کلیک کن.
