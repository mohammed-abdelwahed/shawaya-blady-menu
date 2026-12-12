# شواية بلادي البخاري | Shawaya Blady Menu

**[افتح القائمة مباشرة | Open the live menu](https://mohammed-abdelwahed.github.io/shawaya-blady-menu/)**

قائمة رقمية تفاعلية لمطعم **شواية بلادي البخاري** في الخابورة، سلطنة عُمان. صُممت لتفتح بسرعة من رمز QR على الهاتف، وتعرض الأصناف والأسعار بواجهة عربية واضحة، ثم تجمع الطلب وترسله عبر WhatsApp.

<img width="390" alt="قائمة شواية بلادي على الهاتف" src="docs/screenshot.png" />

An interactive QR menu for **Shawaya Blady Al-Bukhari Restaurant** in Al Khaburah, Oman. It opens quickly on a phone, presents the menu in a clear Arabic interface, and sends the selected order through WhatsApp.

## المميزات | Features

- واجهة عربية مناسبة للهاتف أولًا، مع وضع فاتح وداكن.
- تصفح الأصناف وإضافة الطلب قبل الإرسال عبر WhatsApp.
- تجربة PWA قابلة للتثبيت، مع Service Worker لتسريع الفتح المتكرر.
- موقع ثابت خفيف على GitHub Pages، من غير حسابات للعملاء أو خادم خاص بالمطعم.

## بنية المشروع | Project structure

- `index.html` — الواجهة ومنطق القائمة والطلب.
- `imgs.js` و`imgs2.js` و`imgs3.js` — بيانات/صور الأصناف المضغوطة داخل المشروع.
- `manifest.webmanifest` و`sw.js` و`icon.svg` — إعدادات الـPWA والتخزين المؤقت والأيقونة.

## التشغيل المحلي | Run locally

افتح `index.html` مباشرة في المتصفح، أو شغّل خادمًا ثابتًا بسيطًا من مجلد المشروع:

```bash
python3 -m http.server 8000
```

ثم افتح `http://localhost:8000`.

## تحديث القائمة | Updating the menu

بعد تعديل الأصناف أو الأسعار أو الصور، حدّث اسم الكاش `C` في `sw.js` (مثلًا من `shawaya-v15` إلى `shawaya-v16`) قبل النشر. ده بيجبر هواتف العملاء على تنزيل النسخة الجديدة بدل الاستمرار على القائمة المخزنة.

After changing items, prices, or images, bump the cache name `C` in `sw.js` before publishing so customer phones download the new menu instead of keeping the cached one.

## الحقوق وإعادة الاستخدام | License and reuse

جميع الحقوق محفوظة للمؤلف والعميل. هذا المشروع مصنوع لمطعم محدد؛ يُرجى الاستئذان قبل إعادة استخدام الكود أو الهوية أو الصور أو بيانات القائمة.

All rights reserved by the author and client. This project was made for a specific restaurant; please ask before reusing the code, branding, images, or menu data.

Built by [Digital Nuqta](https://github.com/mohammed-abdelwahed) — websites, QR menus, and digital services for small businesses in Oman.
