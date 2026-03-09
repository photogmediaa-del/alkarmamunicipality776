# 🚀 دليل النشر على GitHub

## الخطوة 1️⃣: إنشاء حساب GitHub

1. اذهب إلى [github.com](https://github.com)
2. انقر على "Sign up"
3. أكمل التسجيل بإدخال بياناتك

## الخطوة 2️⃣: إنشاء مستودع جديد (Repository)

1. بعد تسجيل الدخول، انقر على "+" في الأعلى
2. اختر "New repository"
3. املأ المعلومات:
   - **Repository name**: `my-website` (أو أي اسم تريده)
   - **Description**: وصف مختصر للموقع
   - اختر **Public** (لكي يعمل GitHub Pages مجاناً)
   - ✅ لا تضع علامة على "Add README" (لأننا أنشأناه بالفعل)
4. انقر "Create repository"

## الخطوة 3️⃣: رفع الملفات

### الطريقة الأولى: من خلال واجهة GitHub (الأسهل)

1. في صفحة المستودع الجديد، انقر "uploading an existing file"
2. اسحب جميع الملفات والمجلدات
3. اكتب رسالة commit مثل "Initial commit"
4. انقر "Commit changes"

### الطريقة الثانية: من خلال Git (للمحترفين)

افتح Terminal أو Command Prompt في مجلد المشروع:

```bash
# تهيئة Git
git init

# إضافة جميع الملفات
git add .

# إنشاء commit
git commit -m "Initial commit"

# ربط المستودع المحلي بـ GitHub (استبدل username واسم المشروع)
git remote add origin https://github.com/username/my-website.git

# رفع الملفات
git branch -M main
git push -u origin main
```

## الخطوة 4️⃣: تفعيل GitHub Pages

1. في صفحة المستودع، اذهب إلى **Settings** (الإعدادات)
2. من القائمة الجانبية، اختر **Pages**
3. في قسم "Source":
   - Branch: اختر `main`
   - Folder: اختر `/ (root)`
4. انقر **Save**
5. انتظر 1-2 دقيقة

## الخطوة 5️⃣: الوصول إلى موقعك 🎉

بعد النشر، سيكون رابط موقعك:

```
https://username.github.io/my-website
```

استبدل:
- `username` باسم حسابك في GitHub
- `my-website` باسم المستودع

## 📝 تحديث الموقع

### من خلال الواجهة:
1. افتح الملف الذي تريد تعديله
2. انقر على أيقونة القلم (Edit)
3. قم بالتعديل
4. انقر "Commit changes"

### من خلال Git:
```bash
git add .
git commit -m "وصف التحديث"
git push origin main
```

## 🔧 حل المشاكل الشائعة

### المشكلة: الموقع لا يظهر
**الحل**: انتظر 5-10 دقائق، GitHub Pages يحتاج وقتاً

### المشكلة: الصفحة تظهر 404
**الحل**: تأكد من أن اسم الملف الرئيسي هو `index.html`

### المشكلة: التنسيقات لا تعمل
**الحل**: تأكد من أن مسارات CSS و JS صحيحة في `index.html`

## 🌟 نصائح إضافية

1. **Domain مخصص**: يمكنك ربط نطاق خاص بك من إعدادات Pages
2. **HTTPS**: GitHub Pages يوفر شهادة SSL مجانية تلقائياً
3. **التحديثات**: أي تغيير تقوم به سيظهر خلال دقائق

## 📞 هل تحتاج مساعدة؟

- [توثيق GitHub Pages](https://docs.github.com/en/pages)
- [دروس YouTube بالعربية](https://www.youtube.com/results?search_query=github+pages+شرح)

---

**ملاحظة**: GitHub Pages مجاني للمستودعات العامة فقط.

حظاً موفقاً! 🚀
