# قاصتي - نسخة HTML Android Offline

هذه النسخة تعمل بدون إنترنت وبدون Backend. تسجيل الدخول محلي:

- أدخل أي رقم هاتف صحيح.
- اضغط إرسال رمز التحقق.
- استخدم الرمز: `123456`.

## رفعها إلى GitHub
ارفع كل الملفات والمجلدات إلى مستودع جديد.
إذا لم يظهر مجلد `.github` لأنه مخفي، أنشئ الملف يدويًا في GitHub باسم:

`.github/workflows/android.yml`

ثم انسخ محتوى الملف الموجود في المشروع باسم `android_workflow.yml` والصقه داخله.

## بناء APK
من GitHub افتح Actions ثم شغل `Build Qasati Offline APK`، وبعد النجاح حمّل Artifact باسم `qasati-offline-apk`.
