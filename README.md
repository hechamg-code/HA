# HESHAM ACADEMY — رؤية ثاقبة .. معرفة راسخة

موقع تعليمي فاخر ثنائي اللغة (**العربية RTL / الإنجليزية LTR**) متخصص في **الفيزياء** و**العلوم** بتقنية المحاكاة ثلاثية الأبعاد (**Three.js / WebGL 3D**)، ومصمم ببنية مرنة قابلة للتطوير لإضافة ملفات وأقسام جديدة بسهولة، وجاهز للرفع المباشر إلى **GitHub**.

---

## 1. بنية المجلد الواحد (جاهز لـ GitHub)

```text
hesham-academy/
├── index.html                  # الصفحة الرئيسية وبنية الموقع
├── styles.css                  # التصميم الفاخر المتجاوب (كحلي ملكي + ذهبي)
├── _headers                    # ترويسات الأمان لـ Cloudflare Pages و Netlify
├── .gitignore                  # استثناءات Git
├── .nojekyll                   # لضمان عمل جميع المجلدات على GitHub Pages
├── README.md                   # دليل التطوير والرفع
├── assets/                     # الهوية البصرية الثابتة
│   ├── logo.jpg                # شعار الأكاديمية الرسمي
│   └── hero-video.mp4          # الفيديو الافتتاحي
├── content/                    # مجلدات الملفات التعليمية القابلة للتوسيع
│   ├── documents/              # ملفات PDF، Word، PowerPoint، وأوراق العمل
│   ├── videos/                 # فيديوهات الدروس (MP4 / WebM)
│   ├── images/                 # الصور والمخططات العلمية
│   ├── simulations/            # تجارب HTML / 3D إضافية مستقلة
│   └── audio/                  # ملخصات صوتية
├── data/                       # ملفات البيانات لتوسيع الموقع بدون تعديل HTML
│   ├── resources.js            # تسجيل الملفات والموارد متعددة الصيغ
│   └── sections.js             # إضافة أقسام جديدة بالكامل ديناميكياً
└── js/
    ├── translations.js         # القاموس ثنائي اللغة (AR/EN) والمسارات
    ├── security-analytics.js   # وسائل الحماية + عداد الزوار
    ├── extensible.js           # محرك المكتبة والأقسام الديناميكية
    ├── lab3d.js                # محرك المختبر ثلاثي الأبعاد
    └── app.js                  # منطق التفاعل والواجهة
```

---

## 2. كيفية إضافة ملفات جديدة بمختلف أنواعها (PDF, MP4, PPTX, DOCX, Images, HTML)

1. ضع الملف داخل المجلد المناسب في `content/` (مثل `content/documents/lesson1.pdf` أو `content/videos/optics.mp4`).
2. افتح `data/resources.js` وأضف عنصراً جديداً داخل المصفوفة `window.HESHAM_RESOURCES`:

```javascript
{
  id: "res-lesson-1",
  type: "pdf", // الأنواع المدعومة: pdf | doc | slides | video | image | simulation | audio | archive | link
  track: "physics", // physics | science
  titleAr: "ملخص قوانين نيوتن",
  titleEn: "Newton's Laws Summary",
  descAr: "ملف PDF تفاعلي للطلاب والمعلمين.",
  descEn: "Interactive PDF handout for students and educators.",
  filePath: "content/documents/lesson1.pdf",
  formatLabel: "PDF",
  sizeLabel: "1.4 MB",
  audienceAr: "الطلاب والمعلمون",
  audienceEn: "Students & Educators"
}
```

سيظهر الملف تلقائياً في قسم **المكتبة متعددة الصيغ** مع إمكانية البحث والتصفية والمعاينة.

---

## 3. كيفية إضافة أقسام جديدة للموقع

1. افتح `data/sections.js`.
2. انسخ القالب الموجود داخل `window.HESHAM_CUSTOM_SECTIONS` وعدّل العناوين والعناصر، وسيتم إنشاء القسم تلقائياً في الصفحة وإضافة رابطه في شريط التنقل العلوي إذا كان `showInNav: true`.

---

## 4. خطوات رفع المجلد إلى GitHub

من داخل مجلد `hesham-academy` نفّذ الأوامر التالية:

```bash
git init
git add .
git commit -m "Initial release: HESHAM ACADEMY 3D bilingual platform"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hesham-academy.git
git push -u origin main
```

### خيارات النشر المجاني بعد الرفع إلى GitHub:
- **Cloudflare Pages** أو **Netlify**: اربط مستودع GitHub مباشرة (بدون build command، ومجلد النشر `/`)؛ وسيعمل ملف `_headers` الأمني تلقائياً.
- **GitHub Pages**: من إعدادات المستودع `Settings -> Pages -> Branch: main / root`.
- **تفعيل عداد الزوار السحابي العام:** أنشئ عداداً مجانياً على `counterapi.dev` (V2) ثم ضع رابطه في `COUNTER_API_BASE` داخل `js/security-analytics.js`.
