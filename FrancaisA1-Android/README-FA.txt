ساخت APK اپ Français A1 با GitHub Actions (بدون نصب Android Studio)

۱) وارد GitHub شوید و یک Repository جدید بسازید؛ مثلاً با نام FrancaisA1.
   بهتر است Repository را Public یا Private به انتخاب خودتان بسازید؛ نیازی به افزودن README یا فایل اولیه نیست.

۲) ZIP پروژه را روی کامپیوتر Extract کنید.

۳) محتویات داخل پوشه FrancaisA1-Android را در صفحه Repository از مسیر
   Add file > Upload files بارگذاری کنید. دقت کنید فایل‌ها و پوشه‌ها در ریشه Repository قرار بگیرند؛
   یعنی settings.gradle و build.gradle باید مستقیماً در ریشه باشند و پوشه app و .github هم حفظ شوند.
   فایل .github/workflows/build-apk.yml باید دقیقاً در همین مسیر قرار بگیرد.

۴) پایین صفحه Commit changes را بزنید.

۵) در Repository وارد زبانه Actions شوید و workflow با نام
   Build Français A1 APK را باز کنید. اگر خودکار شروع نشده، Run workflow را بزنید.

۶) پس از سبز شدن اجرای workflow، پایین صفحه اجرای آن در بخش Artifacts، فایل
   FrancaisA1-debug-apk را دانلود کنید و ZIP آن را Extract کنید.

۷) فایل app-debug.apk را به گوشی اندروید منتقل و نصب کنید. ممکن است لازم باشد اجازه نصب
   برنامه از منبعی که فایل را از آن باز می‌کنید فعال شود.

نکته‌ها:
- این workflow نسخه Debug APK می‌سازد؛ برای تست و نصب شخصی مناسب است.
- برای انتشار عمومی در Google Play باید نسخه Release امضاشده ساخته شود.
- محتوای اپ در app/src/main/assets/index.html قرار دارد.
