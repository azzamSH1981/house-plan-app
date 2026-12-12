# مخطط البيت — تطبيق أندرويد (Flutter)

تطبيق Flutter يعرض برنامج «مخطط البيت» داخل WebView، ويعمل بالكامل بدون إنترنت.
الخط العربي ومكتبة PDF مضمّنان داخل التطبيق.

## الطريقة الأولى: بناء الـ APK على GitHub (بدون تثبيت أي شيء)

1. أنشئ مستودعاً جديداً على GitHub (يمكن أن يكون خاصاً).
2. ارفع محتويات هذا المجلد كما هي، ومعها المجلد المخفي `.github`.
   - من الموقع: Add file ← Upload files، ثم اسحب الملفات والمجلدات.
   - ملاحظة: بعض المتصفحات لا ترفع المجلدات المخفية بالسحب. إن لم يظهر `.github/workflows/build-apk.yml` في المستودع،
     أنشئه من الموقع (Add file ← Create new file) والصق محتواه.
3. افتح تبويب **Actions**. سيبدأ البناء تلقائياً، ويستغرق نحو 8 إلى 12 دقيقة.
   (أو اضغط Build APK ← Run workflow لتشغيله يدوياً.)
4. بعد ظهور العلامة الخضراء، افتح البناء ونزّل **house-plan-apk** من قسم Artifacts.
   ستحصل على ملف zip بداخله `app-release.apk`.
5. انقل الملف إلى الجوال وثبّته. قد يطلب أندرويد السماح بالتثبيت من مصادر غير معروفة.

## الطريقة الثانية: البناء على جهازك

المتطلبات: Flutter 3.27 أو أحدث، وAndroid Studio (أو Android SDK)، وJava 17.

```bash
cd house_plan_flutter
flutter create --platforms=android --org com.ruralhouse --project-name house_plan .
flutter pub get
flutter build apk --release
```

الملف الناتج: `build/app/outputs/flutter-apk/app-release.apk`

للتجربة مباشرة على جوال موصول بالكمبيوتر: `flutter run`

## محتويات المشروع

| المسار | الوصف |
|---|---|
| `lib/main.dart` | التطبيق: WebView، ومنتقي الملفات لزر «فتح»، والحفظ والمشاركة |
| `assets/www/index.html` | برنامج الرسم وحساب الكميات |
| `assets/www/jspdf.umd.min.js` | مكتبة إنشاء PDF (رخصة MIT) |
| `assets/www/fonts/` | خط IBM Plex Sans Arabic (رخصة OFL) |
| `.github/workflows/build-apk.yml` | بناء الـ APK تلقائياً على GitHub |

## ملاحظات

- **الحفظ والتصدير:** عند حفظ أي ملف (JSON، PNG، PDF، CSV) تظهر قائمة فيها خياران: «حفظ في الجهاز» (تختار فيه المجلد)، أو «مشاركة».
- **الحفظ التلقائي:** المخطط محفوظ داخل التطبيق، ويبقى بعد إغلاقه. إذا حذفت التطبيق أو مسحت بياناته يُحذف المخطط، فاحفظ نسخة JSON دائماً.
- **ملف التوقيع:** الـ APK الناتج موقّع بمفتاح التطوير، وهذا يكفي للتثبيت المباشر.
  للنشر على Google Play تحتاج مفتاح توقيع خاصاً بك: https://docs.flutter.dev/deployment/android
- **أيقونة التطبيق:** هي أيقونة Flutter الافتراضية. لتغييرها استخدم الحزمة `flutter_launcher_icons`.
- **تحديث البرنامج:** لتحديث برنامج الرسم داخل التطبيق، استبدل `assets/www/index.html` ثم أعد البناء.
  إذا أخذت نسخة الويب، فغيّر رابط مكتبة PDF إلى `jspdf.umd.min.js`، واستبدل خط Google بملفات `fonts/`.
