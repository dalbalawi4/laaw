# دليل ربط نموذج التواصل بـ Google Sheets

## نظرة عامة

يحتوي الموقع على نموذج تواصل في صفحة "تواصل معنا" يجمع البيانات التالية:
- الاسم الكامل
- رقم الجوال
- البريد الإلكتروني
- نوع الخدمة المطلوبة
- الرسالة أو الطلب

## الطريقة الأولى: استخدام Google Apps Script (موصى بها)

### الخطوات:

#### 1. إنشاء Google Sheet جديد
1. افتح [Google Sheets](https://sheets.google.com)
2. أنشئ جدول بيانات جديد
3. في الصف الأول، أضف العناوين التالية:
   - التاريخ والوقت
   - الاسم الكامل
   - رقم الجوال
   - البريد الإلكتروني
   - نوع الخدمة
   - الرسالة

#### 2. إنشاء Google Apps Script
1. في Google Sheet، اذهب إلى: **Extensions** > **Apps Script**
2. احذف الكود الافتراضي والصق الكود التالي:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);
    
    // إضافة صف جديد بالبيانات
    sheet.appendRow([
      new Date(),
      data.name,
      data.phone,
      data.email,
      data.serviceType,
      data.message
    ]);
    
    return ContentService
      .createTextOutput(JSON.stringify({ status: 'success' }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: 'error', message: error.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

3. احفظ المشروع باسم "Contact Form Handler"
4. اضغط على **Deploy** > **New deployment**
5. اختر **Web app**
6. اضبط الإعدادات:
   - **Execute as**: Me
   - **Who has access**: Anyone
7. اضغط **Deploy** وانسخ رابط الـ Web App URL

#### 3. تحديث كود React

في ملف `src/components/Contact.jsx`, استبدل رابط API في دالة `handleSubmit`:

```javascript
const response = await fetch('YOUR_GOOGLE_APPS_SCRIPT_URL_HERE', {
  method: 'POST',
  mode: 'no-cors',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(formData),
});
```

**ملاحظة مهمة**: عند استخدام `mode: 'no-cors'`، لن تتمكن من قراءة الاستجابة، لكن البيانات ستُرسل بنجاح.

## الطريقة الثانية: استخدام خدمة وسيطة (SheetDB, Sheety)

### استخدام SheetDB:

1. اذهب إلى [SheetDB.io](https://sheetdb.io/)
2. أنشئ حساب مجاني
3. اربط Google Sheet الخاص بك
4. احصل على API endpoint
5. استخدم الـ endpoint في كود React

### مثال على الكود:

```javascript
const response = await fetch('https://sheetdb.io/api/v1/YOUR_SHEET_ID', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    data: [
      {
        'التاريخ والوقت': new Date().toISOString(),
        'الاسم الكامل': formData.name,
        'رقم الجوال': formData.phone,
        'البريد الإلكتروني': formData.email,
        'نوع الخدمة': formData.serviceType,
        'الرسالة': formData.message,
      }
    ]
  }),
});
```

## الطريقة الثالثة: استخدام Backend منفصل

يمكنك إنشاء Backend بسيط باستخدام:
- Node.js + Express
- Python + Flask
- أي خدمة Serverless (Vercel Functions, Netlify Functions)

وربطه بـ Google Sheets API مباشرة.

## ملاحظات أمنية

1. **لا تشارك API keys** في الكود الأمامي
2. استخدم **Environment Variables** للمعلومات الحساسة
3. أضف **Rate Limiting** لمنع الإساءة
4. استخدم **CAPTCHA** لمنع الرسائل الآلية (مثل Google reCAPTCHA)

## اختبار النموذج

بعد إعداد الربط:
1. املأ النموذج في الموقع
2. اضغط "إرسال الرسالة"
3. تحقق من Google Sheet للتأكد من وصول البيانات

## الدعم الفني

في حال واجهت أي مشاكل في الربط، يمكنك:
- مراجعة وثائق Google Apps Script
- استخدام خدمات وسيطة مثل Zapier أو Make (Integromat)
- التواصل مع مطور لإعداد Backend مخصص

