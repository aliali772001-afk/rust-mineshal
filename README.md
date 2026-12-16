# Rust Mini Shell (Android + Desktop)

واجهة نوافذ مصغرة وخفيفة جداً بلغة **Rust** مبنية بمكتبة `eframe / egui`، تدعم التشغيل على **أندرويد (APK)** وسطح المكتب.

## طريقة الحصول على ملف APK من GitHub تلقائياً
1. أنشئ مستودعاً جديداً في حسابك على GitHub (مثلاً `rust-mini-shell`).
2. ارفع محتويات هذا المجلد إليه (مع مجلد `.github/workflows/build-apk.yml`).
3. انتقل إلى تبويب **Actions** في المستودع، واضغط على **Build Android APK**.
4. بعد انتهاء البناء، ستجد ملف **rust-mini-shell-apk** في قسم **Artifacts** جاهزاً للتحميل والتثبيت على هاتفك.

## البناء محلياً
```bash
cargo apk build --release
```
