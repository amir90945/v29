# راه‌اندازی سریع VordexFX 4.0.1

## ۱. استخراج

```bash
mkdir -p vordexfx
unzip VordexFX_PRO_Bot_v4.0.1_RAILWAY_BUILD_FIXED.zip -d vordexfx
cd vordexfx
```

همه فایل‌ها داخل همین ZIP هستند. فایل `vordex_runtime.zip` یک نسخه پشتیبان Build است؛ آن را در ریشه پروژه نگه دارید و دستی Extract نکنید.


## استقرار از طریق GitHub و Railway

پس از Extract، تمام فایل‌ها را در ریشه Repository آپلود کنید. وجود این سه فایل را حتماً بررسی کنید:

```text
Dockerfile
restore_runtime.py
vordex_runtime.zip
```

در Railway نیازی به Start Command سفارشی نیست؛ `railway.toml` و Dockerfile موجود استفاده می‌شوند.

## ۲. تنظیم Environment

```bash
cp .env.example .env
nano .env
```

حداقل موارد زیر را وارد کنید:

```env
BOT_TOKEN=توکن_واقعی_BotFather
ADMIN_IDS=آیدی_عددی_مدیر
PUBLIC_CHANNEL_ID=-100xxxxxxxxxx
PRIVATE_CHANNEL_ID=-100xxxxxxxxxx
BOT_USERNAME=UsernameBot
```

SQLite به‌صورت پیش‌فرض در `data/vordex.sqlite3` ساخته می‌شود. برای چند Replica می‌توانید `DATABASE_URL` مربوط به PostgreSQL را تنظیم کنید.

## ۳. بررسی قبل از اجرا

```bash
python restore_runtime.py
python scripts/preflight.py
```

بررسی آنلاین توکن و دسترسی کانال:

```bash
python scripts/preflight.py --online
```

## ۴. فعال‌سازی Custom Emoji دکمه‌ها

```bash
python scripts/setup_custom_emoji.py --owner-id YOUR_TELEGRAM_ID
```

اسکریپت شناسه‌های `UI_EMOJI_*_ID` را در `.env.custom_emoji` می‌نویسد و ربات در Restart بعدی آن را خودکار می‌خواند. برای Railway می‌توانید همان مقادیر خروجی را در Variables قرار دهید. پس از تنظیم، استیکر مربوط کنار عنوان دکمه نمایش داده می‌شود؛ بدون آن نیز Unicode Fall Back فعال است.

## ۵. Docker

```bash
docker compose build
docker compose up -d
docker compose logs -f bot
```

## ۶. بکاپ رمزگذاری‌شده اختیاری

```env
BACKUP_ENCRYPTION_KEY=یک_کلید_حداقل_۱۶_کاراکتری
EXTERNAL_BACKUP_URL=https://example.com/presigned-upload-url
```

اجرای دستی:

```bash
python scripts/backup.py
```

## ۷. Health و Metrics اختیاری

```env
HEALTH_HOST=0.0.0.0
HEALTH_PORT=8080
```

مسیرها: `/healthz`، `/readyz` و `/metrics`.
