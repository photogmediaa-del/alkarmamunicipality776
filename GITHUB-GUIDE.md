# 📘 دليل الرفع على GitHub

## خطوات الرفع بالتفصيل

### الخطوة 1: إنشاء حساب GitHub
1. اذهب إلى [github.com](https://github.com)
2. اضغط "Sign up"
3. أدخل بياناتك وأكمل التسجيل

### الخطوة 2: إنشاء Repository جديد
1. اضغط على "+" في الأعلى
2. اختر "New repository"
3. اسم المستودع: `my-website`
4. اجعله Public
5. اضغط "Create repository"

### الخطوة 3: رفع الملفات

#### طريقة 1: السحب والإفلات (الأسهل)
1. في صفحة المستودع، اضغط "uploading an existing file"
2. اسحب جميع الملفات والمجلدات
3. اكتب "Initial commit" في المربع
4. اضغط "Commit changes"

#### طريقة 2: Git Command Line
```bash
# في مجلد المشروع
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/my-website.git
git push -u origin main
```

### الخطوة 4: تفعيل GitHub Pages
1. اذهب إلى Settings
2. اختر Pages من القائمة
3. في Source:
   - Branch: main
   - Folder: / (root)
4. اضغط Save
5. انتظر 2-3 دقائق

### الخطوة 5: الوصول للموقع
رابط موقعك:
```
https://USERNAME.github.io/my-website
```

## 🔄 تحديث الموقع

### من الواجهة:
1. افتح الملف
2. اضغط على أيقونة القلم
3. عدّل
4. Commit changes

### من Terminal:
```bash
git add .
git commit -m "وصف التحديث"
git push
```

## ❓ حل المشاكل

**الموقع لا يظهر؟**
- انتظر 5-10 دقائق
- تأكد من اسم الملف: `index.html`

**CSS لا يعمل؟**
- تأكد من المسارات في HTML

**خطأ 404؟**
- تحقق من اسم الملف الرئيسي

## 💡 نصائح
- استخدم أسماء ملفات بالإنجليزية
- تجنب المسافات في الأسماء
- احفظ الصور بصيغ صغيرة (WebP/JPEG)

حظاً موفقاً! 🚀
