# محتویات بسته VordexFX PRO Bot 4.0.1

این نسخه یک بسته All-in-One است و تمام اجزای لازم را مستقیماً در ZIP اصلی دارد.

```text
main.py, bot.py, config.py
core/                 # DB، Backup، Observability، Domain و زیرساخت
modules/              # ۳۹ ماژول کنترلی و قابلیت‌های عملیاتی
ui/                   # Factory یکپارچه دکمه و Custom Emoji
assets/ui_stickers/   # Emoji 100px، Sticker 512px و Preview
scripts/              # Preflight، Backup، Docker entrypoint و Emoji setup
webapp/               # Mini App قبلی؛ بدون تغییر در نسخه 4
systemd/, nginx/    # استقرار VPS
tests/                # ۲۳۰ تست خودکار
data/                 # دیتابیس و Seed موجود پروژه
```

## فایل‌های مهم نسخه 4

```text
modules/admin_control_center.py
modules/portfolio.py
modules/education.py
modules/missions.py
modules/support.py
modules/advanced_features.py
modules/broadcast_queue.py
core/backup_service.py
V4.0.0_ENTERPRISE_ADMIN_CONTROL_FA.md
IMPLEMENTATION_MATRIX_FA.md
MIGRATION_GUIDE_V4_FA.md
```

`vordex_runtime.zip` در ریشه بسته، Fallback مخصوص Build ناقص GitHub/Railway است. `restore_runtime.py` فقط در صورت نبود فایل‌های ضروری، آن را پس از کنترل SHA-256 و CRC استخراج می‌کند.


## فایل اصلاح استقرار 4.0.1

```text
vordex_runtime.zip                 # Runtime بازیابی خودکار Build
V4.0.1_RAILWAY_BUILD_FIX_FA.md     # گزارش اصلاح خطای Railway
```
