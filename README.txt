الدخيل المغربية - ملفات PWA

الملفات:
- index.html        الصفحة الرئيسية للعبة
- manifest.json     معلومات التطبيق (الاسم، الأيقونة، وضع Fullscreen)
- sw.js             Service Worker للعمل بدون إنترنت
- icons/            أيقونات التطبيق (192 و512)

خطوات النشر على رابط HTTPS عام (بالهاتف فقط):
1) أنشئ حساب مجاني على github.com من المتصفح.
2) أنشئ مستودع جديد باسم dakhil وخليه Public.
3) ارفع كل الملفات (index.html و manifest.json و sw.js و README.txt).
   باش ترفع مجلد icons: اضغط Add file ثم Create new file واكتب الاسم icons/icon-192.png وألصق الملف، أو ارفع الصور مباشرة وغيّر أسمائها.
4) من Settings ديال المستودع اختار Pages، وفي Source اختار Deploy from a branch ثم main و / (root).
5) بعد دقيقة غادي يتعطى رابط مثل: https://USERNAME.github.io/dakhil/
   افتح الرابط في Chrome على Android.

تثبيت التطبيق: من قائمة Chrome (النقط الثلاث) اختار "Install app" أو "Add to Home screen".

تحويل إلى APK بالهاتف:
1) افتح https://www.pwabuilder.com من Chrome.
2) حط رابط GitHub Pages اللي عطاك إياه، واضغط Start.
3) اختار Android ثم Generate، ومن بعد Download.
4) فالملف اللي تنزّل كاين APK. احتفظ بملف التوقيع (signing key) وبـ assetlinks.json.
5) إلا بغيتي التطبيق يتفتح بدون شريط المتصفح، ارفع assetlinks.json لـ .well-known/assetlinks.json فنفس المستودع.
6) ثبّت الـ APK: فالإعدادات فعّل "السماح بالتثبيت من مصادر غير معروفة" لـ Chrome أو الملفات.

ملاحظة: بيانات اللاعبين والإعدادات كتتحفظ فالجهاز (localStorage).
