# راهنمای تبدیل پروژه «هم‌یار دهم» به فایل APK

این پوشه یک پروژه آماده اندروید (WebView) است که جدیدترین نسخه اپلیکیشن `hamyar_dahom.html` را در خود جای داده است.

## روش ۱: ساخت خودکار APK بدون نصب برنامه (GitHub Actions)
1. یک مخزن (Repository) جدید در GitHub بسازید.
2. تمام محتوای این پوشه (از جمله پوشه مخفی `.github`) را آپلود/Push کنید.
3. وارد تب **Actions** شوید و روی Workflow به نام **Build Android APK** کلیک کنید (اگر خودکار شروع نشد، دکمه **Run workflow** را بزنید).
4. پس از حدود ۲ دقیقه، از بخش **Artifacts** فایل `hamyar-dahom-debug-apk` را دانلود و روی گوشی اندروید نصب کنید.

## روش ۲: ساخت با Android Studio
1. نرم‌افزار Android Studio را باز کنید و گزینه **Open** را بزنید و این پوشه را انتخاب کنید.
2. صبر کنید تا Gradle همگام‌سازی (Sync) شود.
3. از منوی بالا مسیر **Build > Build Bundle(s) / APK(s) > Build APK(s)** را انتخاب کنید.
4. فایل خروجی در مسیر `app/build/outputs/apk/debug/app-debug.apk` آماده نصب است.
