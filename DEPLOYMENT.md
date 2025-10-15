# دليل نشر الموقع

هذا الدليل يشرح كيفية نشر موقع المحامي عبدالرحمن منصور البلوي على الإنترنت.

## 📋 قبل البدء

تأكد من:
- ✅ اختبار الموقع محلياً
- ✅ تحديث جميع معلومات الاتصال
- ✅ ربط نموذج التواصل بـ Google Sheets
- ✅ استبدال الصور بالصور الفعلية
- ✅ مراجعة جميع النصوص والمحتوى

## 🚀 خيارات النشر

### الخيار 1: النشر على Vercel (موصى به)

**المميزات:**
- نشر مجاني
- سرعة عالية
- SSL مجاني
- تحديثات تلقائية من Git

**الخطوات:**

1. **إنشاء حساب على Vercel**
   - اذهب إلى [vercel.com](https://vercel.com)
   - سجّل دخول باستخدام GitHub

2. **رفع المشروع إلى GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

3. **ربط المشروع بـ Vercel**
   - اضغط "New Project"
   - اختر المستودع من GitHub
   - اضبط الإعدادات:
     - Framework Preset: Vite
     - Build Command: `pnpm run build`
     - Output Directory: `dist`
   - اضغط "Deploy"

4. **ربط نطاق مخصص (اختياري)**
   - اذهب إلى Settings > Domains
   - أضف نطاقك المخصص
   - اتبع التعليمات لتحديث DNS

### الخيار 2: النشر على Netlify

**الخطوات:**

1. **إنشاء حساب على Netlify**
   - اذهب إلى [netlify.com](https://netlify.com)
   - سجّل دخول

2. **نشر المشروع**
   ```bash
   # تثبيت Netlify CLI
   npm install -g netlify-cli
   
   # بناء المشروع
   pnpm run build
   
   # النشر
   netlify deploy --prod
   ```

3. **أو استخدام واجهة الويب**
   - اسحب وأفلت مجلد `dist` في Netlify

### الخيار 3: النشر على GitHub Pages

**الخطوات:**

1. **تثبيت gh-pages**
   ```bash
   pnpm add -D gh-pages
   ```

2. **تحديث package.json**
   ```json
   {
     "homepage": "https://username.github.io/repo-name",
     "scripts": {
       "predeploy": "pnpm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

3. **النشر**
   ```bash
   pnpm run deploy
   ```

### الخيار 4: النشر على استضافة تقليدية (cPanel)

**الخطوات:**

1. **بناء المشروع**
   ```bash
   pnpm run build
   ```

2. **رفع الملفات**
   - افتح cPanel
   - اذهب إلى File Manager
   - ارفع محتويات مجلد `dist` إلى `public_html`

3. **إعداد .htaccess**
   أنشئ ملف `.htaccess` في `public_html`:
   ```apache
   <IfModule mod_rewrite.c>
     RewriteEngine On
     RewriteBase /
     RewriteRule ^index\.html$ - [L]
     RewriteCond %{REQUEST_FILENAME} !-f
     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteRule . /index.html [L]
   </IfModule>
   ```

## 🔧 إعدادات ما بعد النشر

### 1. إعداد Google Analytics (اختياري)

أضف في `index.html` قبل `</head>`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 2. إعداد Google Search Console

1. اذهب إلى [search.google.com/search-console](https://search.google.com/search-console)
2. أضف موقعك
3. تحقق من الملكية
4. أرسل sitemap.xml

### 3. إعداد SSL/HTTPS

- **Vercel/Netlify**: تلقائي
- **استضافة تقليدية**: استخدم Let's Encrypt من cPanel

### 4. تحسين الأداء

- ✅ تفعيل Compression (Gzip/Brotli)
- ✅ تفعيل Browser Caching
- ✅ استخدام CDN للصور
- ✅ تصغير CSS/JS (تلقائي في Vite)

## 🔍 اختبار الموقع بعد النشر

### قائمة التحقق:

- [ ] جميع الصفحات تعمل بشكل صحيح
- [ ] الصور تظهر بشكل صحيح
- [ ] نموذج التواصل يعمل
- [ ] أزرار واتساب والاتصال تعمل
- [ ] الموقع متجاوب على الجوال
- [ ] سرعة التحميل جيدة
- [ ] SSL/HTTPS يعمل
- [ ] Google Maps يظهر بشكل صحيح

### أدوات الاختبار:

- [PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)
- [Mobile-Friendly Test](https://search.google.com/test/mobile-friendly)
- [SSL Checker](https://www.sslshopper.com/ssl-checker.html)

## 🔄 التحديثات المستقبلية

### على Vercel/Netlify:
- فقط ادفع التغييرات إلى Git
- النشر سيحدث تلقائياً

### على استضافة تقليدية:
```bash
# بناء المشروع
pnpm run build

# رفع محتويات dist عبر FTP/cPanel
```

## 🆘 حل المشاكل الشائعة

### المشكلة: الصفحة فارغة بعد النشر
**الحل:**
- تحقق من Console في المتصفح
- تأكد من رفع جميع الملفات
- تحقق من مسارات الملفات

### المشكلة: الصور لا تظهر
**الحل:**
- تأكد من رفع مجلد assets
- تحقق من مسارات الصور في الكود

### المشكلة: نموذج التواصل لا يعمل
**الحل:**
- تحقق من رابط Google Apps Script
- تأكد من صلاحيات النشر في Google Script

## 📞 الدعم

للحصول على مساعدة في النشر:
- راجع وثائق المنصة المستخدمة
- تواصل مع الدعم الفني للاستضافة
- استشر مطور ويب محترف

## 🎉 تهانينا!

بعد اكتمال النشر، موقعك الآن متاح على الإنترنت! 🚀

