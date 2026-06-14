# NEDAL · LAST CHANCE

متتبّع التزام يومي (PWA) لمدة ١٥ يوم — مهام يومية بتقييم لكل مهمة، مؤقّت تركيز، التزامات، وسجلّ سلسلة الالتزام. كل البيانات تُحفظ محليًا على جهازك (localStorage)، ويعمل التطبيق بالكامل بدون إنترنت.

A daily commitment tracker built as an installable Progressive Web App. Arabic, RTL, offline-first. No backend — all data lives in your browser's `localStorage`.

## ✨ المزايا / Features

- **مهام اليوم** — تقييم لكل مهمة (✕ ما عملت · ◐ الحد الأدنى · ✓ كامل).
- **مؤقّت تركيز** — ٢٥ / ٤٥ / ٦٠ دقيقة مع اهتزاز عند الانتهاء.
- **سجلّ الالتزام** — شبكة ١٥ يوم تُظهر الأيام المحسوبة والفائتة.
- **سلسلة (Streak)** — حالية وأطول سلسلة + متوسط الأداء.
- **نسخ احتياطي** — تصدير/استقبال JSON.
- **PWA** — قابل للتثبيت على الجوال وسطح المكتب، ويعمل أوفلاين عبر Service Worker.

## 🚀 التشغيل محليًا / Run locally

الـ Service Worker يحتاج `https` أو `localhost`. شغّل خادمًا محليًا بسيطًا:

```bash
# Python
python -m http.server 8000
# ثم افتح http://localhost:8000
```

أو افتح `index.html` مباشرة لتجربة الواجهة (بدون ميزات التثبيت/الأوفلاين).

## 🌐 النشر على GitHub Pages / Deploy

1. ادخل إلى **Settings → Pages** في المستودع.
2. Source: **Deploy from a branch** → Branch: `main` / مجلد `/ (root)`.
3. احفظ، وبعد دقائق يصبح التطبيق على:
   `https://nedal-alhaj.github.io/NEDAL-LAST-CHANCE/`

كل المسارات نسبية، فيعمل التطبيق تحت المجلد الفرعي للمستودع بدون تعديل.

## 📁 البنية / Structure

```
index.html            # التطبيق كامل (HTML + CSS + JS)
manifest.json         # بيان الـ PWA
service-worker.js     # التخزين المؤقت / الأوفلاين
icons/                # أيقونات 192/512 (any + maskable)
apple-touch-icon.png  # أيقونة iOS
favicon.png
```
