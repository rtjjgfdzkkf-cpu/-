# GEO MINER PRO — prototype 0.1.0

نسخة تأسيسية لتطبيق استكشاف وتعدين يعمل بأسلوب Offline-first.

## الموجود في هذه النسخة
- واجهة عربية رئيسية.
- تصوير العينة من كاميرا الهاتف.
- محاولة تسجيل GPS دون الحاجة إلى الإنترنت.
- حفظ الصورة الأصلية دون تعديل ونسخة موسومة منفصلة.
- حفظ بيانات العينات محلياً في ملفات التطبيق.
- دفتر عينات مع تفاصيل الصور والإحداثيات.
- حاسبة أولية للذهب المحتوى والمسترجع نظرياً.
- شاشات تأسيسية للخرائط الأوفلاين والمكتبة والأكاديمية.

## متطلبات التشغيل
- Flutter SDK حديث.
- Android Studio أو VS Code مع Flutter extension.
- جهاز Android أو محاكي.

## التشغيل
```bash
flutter pub get
flutter run
```

## بناء APK تجريبي
```bash
flutter build apk --release
```
سيكون الملف عادة في:
`build/app/outputs/flutter-apk/app-release.apk`

## أذونات Android
أضف داخل `android/app/src/main/AndroidManifest.xml` قبل وسم `<application>`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

في Android 10 وما بعده، طلب إذن الموقع أثناء الاستخدام يتم من خلال geolocator. لا يلزم إذن تخزين عام لأن الصور تحفظ داخل مساحة التطبيق الخاصة.

## ملاحظات مهمة
- الخرائط الجغرافية الفعلية غير مضمّنة بعد؛ يجب إضافة حزم MBTiles مرخصة وطبقات جيولوجية موثوقة.
- الصور العلمية للمكتبة غير مضمّنة بعد؛ يجب إدراج صور أصلية مرخصة ومراجعة علمياً.
- التفعيل التجاري وربط الجهاز والخادم ولوحة إدارة التراخيص لم تُنفذ في هذه النسخة.
- هذه نسخة مصدر أولية وليست APK جاهزاً للتثبيت.
- اختبر أذونات الكاميرا والموقع على جهاز Android فعلي قبل الاستخدام الميداني.
