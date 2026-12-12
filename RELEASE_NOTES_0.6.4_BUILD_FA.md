# تغییرات نسخه 0.6.4 — اصلاح ساخت APK

این نسخه، قابلیت‌های API و DataCore نسخه 0.6.3 را حفظ می‌کند و خطای واقعی کامپایل Kotlin را که در GitHub Actions مشاهده شد اصلاح می‌کند.

- مهاجرت `kotlinOptions.jvmTarget` به Kotlin typed `compilerOptions` DSL با JVM 17.
- Gradle 8.14.4 و Android Gradle Plugin 8.13.2 در ترکیب سازگار.
- هم‌ترازسازی Kotlin Android و Compose Compiler روی 2.3.21؛ نسخه AGP 8.13.2 از R8 سازگار با Kotlin 2.3 استفاده می‌کند.
- تثبیت Compose BOM روی 2026.06.01؛ شاخه Compose 1.11.x برای compileSdk 36. نسخه‌های Compose 1.12 به بعد به compileSdk 37 و AGP 9 نیاز دارند.
- حذف Workflowهای موازی/قدیمی از بسته؛ فقط یک Workflow ساخت در مخزن جدید باقی می‌ماند.
- خاموش‌کردن Gradle Actions Cache در build برای جلوگیری از اختلال cache service.
- ارتقای اکشن‌های GitHub به نسل‌های Node 24.
- بررسی امضای APK و محاسبه SHA-256 پس از ساخت.
- به‌روزرسانی versionName به 0.6.4 و versionCode به 64.

توجه: این اصلاحات ناسازگاری مشخص‌شده در گزارش قبلی را رفع می‌کنند، اما تا زمانی که GitHub Actions کامل سبز نشود، ساخت APK را موفق اعلام نمی‌کنیم.
