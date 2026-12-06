# دليل الشرح والمناقشة الكامل — Member 5 (Abdelrahman Abdallah)

**مشروع:** CyberCompass — *Navigate the digital world safely*  
**دورك في المشروع:**
1. **تصميم النظام العام للموقع (Design System):** `css/global.css`
2. **صفحة الإنترنت الآمن (Safe Internet):** `pages/safe-internet.html` + `css/safe-internet.css`
3. **تعديل الصور بالفوتوشوب:** `images/original/member5/original.png` + `images/edited/member5/edited.png` + `images/PSD/member5/image5-Aboelwafa.psd`

---

## أولاً: مقدمة سريعة للمناقشة (تقولها في 30 ثانية)
> "أنا مسؤول عن حاجتين في المشروع:
> 1) **الـ Design System العام (`global.css`)**: وحّدت فيه الألوان والخطوط والمسافات والـ Navbar والـ Footer والكروت والأزرار باستخدام CSS Variables عشان كل التيم يطلع بنفس الشكل.
> 2) **صفحة Safe Internet (`safe-internet.html` + `safe-internet.css`)**: مبنية بـ HTML5 و CSS3 فقط بدون JavaScript، ومقسّمة لـ 6 أجزاء واضحة بتغطي التصفح الآمن، الواي فاي العام، فحص الروابط المزيفة، وجدول مقارنة سريع، مع صورة معدّلة بـ 4 تقنيات في Photoshop/Photopea."

---

## ثانياً: شرح الـ HTML بلوك ببلوك (`pages/safe-internet.html`)

### 1. رأس الصفحة والـ Navbar
- **`<!doctype html>` و `<html lang="en">`**: تعريف إن الملف HTML5 واللغة إنجليزية.
- **`<meta name="viewport" content="width=device-width, initial-scale=1">`**: ضروري عشان الـ Responsive Design يشتغل صح على الموبايل والتابلت.
- **الربط بملفين CSS**:
  - `../css/global.css` (الأساس العام الأول)
  - `../css/safe-internet.css` (تنسيقات صفحتك بعده)
- **`<a class="skip-link" href="#main-content">`**: رابط إتاحة (Accessibility) لمستخدمي الكيبورد عشان ينطوا مباشرة للمحتوى.
- **الـ Navbar (`<header class="navbar">`)**:
  - فيه `<input type="checkbox" id="nav-toggle">` مع `<label for="nav-toggle">` لعمل قائمة الموبايل **بـ CSS فقط بدون JavaScript**.
  - رابط صفحتك عليه `aria-current="page"` عشان يظهر تحته الخط المضيء.

---

### 2. PART 1 — الهيرو العلوي (`.page-head`)
```html
<section class="page-head safe-head" aria-labelledby="safe-internet-title">
```
- **الوظيفة:** يعرض عنوان الصفحة ووصفها على الشمال، وصورة `images/image_for_page/safe.jpg` داخل إطار متوهج (`.hero-media`) على اليمين.
- **شرح الـ Syntax:**
  - `aria-labelledby="safe-internet-title"`: بيربط الـ `<section>` بعنوانه `<h1>` لقارئات الشاشة.
  - `width="1200" height="800"`: بيحجز مساحة الصورة في المتصفح قبل ما تحمل عشان الصفحة ما تتهزش (Prevent Layout Shift).
  - `decoding="async"`: يخلي المتصفح يفك ضغط الصورة في الخلفية بدون ما يبطّئ عرض النص.

---

### 3. PART 2 — القاعدة السريعة في 3 خطوات (`.safe-pillars`)
```html
<div class="safe-pillars" role="list" aria-label="Three core safe internet habits">
```
- **الوظيفة:** 3 كروت متساوية تلخص فكرة الصفحة كلها في 3 كلمات:
  1. **Pause** (توقف 3 ثواني)
  2. **Verify** (تحقق من الدومين)
  3. **Protect** (فعّل التحديثات والـ MFA)
- **شرح الـ Syntax:** كل كارت واخد كلاسين: `card` (من `global.css` للشكل والخلفية والحدود) + `safe-pillar` (من `safe-internet.css` لترتيب المحتوى الداخلي).

---

### 4. PART 3 — الـ Feature Box الرئيسي (`.safe-feature`)
```html
<div class="safe-feature">
  <figure class="card safe-figure"> ... </figure>
  <div class="card safe-feature-card"> ... </div>
</div>
```
- **الوظيفة:** عمودين جنب بعض بـ **Flexbox** — صورتك المعدّلة (`edited.png`) على الشمال، ونص **"Think before you connect"** + قائمة 3 نقاط (`<ul class="check-list">`) على اليمين.
- **شرح الـ Syntax:**
  - `<figure>` و `<figcaption>`: عناصر HTML دلالية (Semantic) لربط الصورة بالتعليق اللي تحتها.
  - `loading="lazy"`: تأجيل تحميل الصورة لحد ما المستخدم ينزل عندها بالسكرول لتحسين السرعة.

---

### 5. PART 4 — شبكة الـ 7 مواضيع الأساسية (`.safe-grid`)
- **الوظيفة:** 7 كروت (`<article class="card safe-card">`) بتغطي:
  1. Safe browsing
  2. Trusted downloads only
  3. Checking website URLs
  4. Public Wi-Fi safety
  5. Automatic updates
  6. Suspicious attachments
  7. Two-step protection (MFA)
- **شرح الـ Syntax:**
  - `<article>`: عنصر دلالي لأن كل كارت يمثل وحدة محتوى مستقلة بذاتها.
  - `<svg ...>` جوه `.icon-badge`: أيقونات فيكتور مرسومة بالكود (Scalable Vector Graphics) بتفضل حادة في أي مقاس ومش بتحتاج تحميل ملفات صور خارجية، وعليها `aria-hidden="true"` لأنها للزينة فقط.

---

### 6. PART 5 — الأدوات العملية (`.safe-lower`)
- **الوظيفة:** عمودين متجاورين بـ **CSS Grid**:
  - **الشمال (`.safe-checklist-card`):** قائمة فحص الواي فاي العام من 7 خطوات.
  - **اليمين (`.safe-url-card`):** مقارنة عملية بين رابط سليم (`badge--success`) ورابط خادع (`badge--danger` + `code--danger`) بتوضح خدعة الـ Subdomain.
- **شرح الـ Syntax:** استخدام `<code class="code">` لعرض الروابط بخط برمجي واضح (`Monospace`) يسهّل قراءة الدومين.

---

### 7. PART 6 — جدول المقارنة السريع (`.safe-table`)
```html
<div class="safe-table-wrap">
  <table class="safe-table">
    <thead>
      <tr>
        <th scope="col">Everyday situation</th> ...
```
- **الوظيفة:** تلخيص 5 مواقف يومية في جدول يقارن بين **Risky habit** و **Safe habit**.
- **شرح الـ Syntax:**
  - `<thead>` و `<tbody>`: لفصل صف العناوين عن صفوف البيانات.
  - `scope="col"`: يحدد إن الخلية دي عنوان عمود (مهم للـ Accessibility).
  - `.safe-table-wrap` مع `overflow-x: auto`: يخلي الجدول يعمل سكرول أفقي لو الشاشة ضيقة جدًا بدون ما يكسر عرض الصفحة.

---

## ثالثاً: شرح الـ CSS والـ Syntax (`safe-internet.css` و `global.css`)

### 1. نظام الـ Design Tokens (`:root` في `global.css`)
- بنعرّف متغيرات CSS زي `--bg: #040b18;`, `--accent: #2ee6ff;`, `--space-5: 1.5rem;` في مكان واحد (`:root`).
- في `safe-internet.css` بنستخدمهم بـ `var(--accent)` بدل كتابة الألوان أو المقاسات يدويًا.
- **الميزة:** لو غيرنا لون أو مقاس في `global.css`، الموقع كله بيتحدّث تلقائيًا في ثانية.

### 2. حصر التنسيقات (Scoping)
- كل Selector في `safe-internet.css` بيبدأ بـ `#safe-internet` (مثلاً `#safe-internet .safe-grid`).
- **الميزة:** يمنع تمامًا إن تنسيق صفحتك يبوظ أو يتعارض مع تنسيق أي عضو تاني في التيم.

### 3. الفرق بين Flexbox و CSS Grid في صفحتك
- **Flexbox (`display: flex` في `.safe-feature`)**: استخدمناه لترتيب عنصرين جنب بعض في صف واحد (الصورة + الكارت) مع `flex: 1 1 var(--split-media)` عشان يملوا المساحة بالتساوي ويتحولوا لعمود (`flex-direction: column`) في التابلت.
- **CSS Grid (`display: grid`)**: استخدمناه للشبكات متعددة الأعمدة:
  - `grid-template-columns: repeat(3, minmax(0, 1fr))` للـ 3 خطوات.
  - `grid-template-columns: repeat(2, minmax(0, 1fr))` للـ Checklist والـ URL Checker.
  - `minmax(0, 1fr)` مهم جدًا عشان يمنع النص الطويل (زي الروابط) من توسيع العمود وكسر التصميم.

### 4. الـ Responsive Design (Media Queries)
- **`@media (max-width: 1024px)` (التابلت):**
  - `.safe-feature` تتحول من صف لعمود (`flex-direction: column`).
  - `.safe-lower` تتحول من عمودين لعمود واحد (`grid-template-columns: 1fr`).
- **`@media (max-width: 768px)` (الموبايل):**
  - `.safe-pillars` و `.safe-grid` يتحولوا لعمود واحد (`1fr`).

### 5. حركة خط الـ Navbar بدون JavaScript (`global.css`)
- كل رابط واخد `::after` بعرضه تحت النص مع `transform: scaleX(0)`.
- عند الـ `:hover` أو `aria-current="page"` بيتحول لـ `scaleX(1)`.
- واستخدمنا `.nav-links:hover a[aria-current='page']:not(:hover)::after { transform: scaleX(0); }` عشان الخط يختفي من `Home` مؤقتًا وينتقل مع حركة الماوس على أي رابط تاني!

---

## رابعاً: شرح شغل الفوتوشوب (`image5-Aboelwafa.psd`)
استخدمنا **4 تقنيات** (المطلوب في المشروع 3 على الأقل) كلها بنظام **Adjustment Layers** غير مدمرة للصورة الأصلية:
1. **Crop Tool (`C`):** قص الأطراف المشتتة والتركيز على الشخص واللابتوب.
2. **Brightness / Contrast Adjustment Layer:** رفع الإضاءة (`+10`) والتباين (`+15`) لتوضيح التفاصيل.
3. **Color Balance Adjustment Layer:** تعديل الألوان نحو الأزرق والسيان (`Cyan -15`, `Blue +20`) عشان الصورة تليق بهوية الأمن السيبراني وتندمج مع خلفية الموقع الداكنة.
4. **Hue / Saturation Adjustment Layer:** موازنة تشبع الألوان لتبدو طبيعية ومريحة للعين.

---

## خامساً: أسئلة متوقعة من الدكتور أو المعيدة وإجاباتها

**س1: ليه مفيش JavaScript خالص في الموقع؟ وإزاي قائمة الموبايل شغالة؟**  
ج: المطلوب في الكورس HTML5 + CSS3 فقط. قائمة الموبايل معمولة بتقنية الـ **Checkbox Hack**: عندنا `<input type="checkbox" id="nav-toggle">` مخفي، وزرار المنيو هو `<label for="nav-toggle">`، ولما المستخدم يضغط عليه بنستخدم قاعدة CSS: `.nav-toggle:checked ~ .nav { display: block; }`.

**س2: إيه الفرق بين `padding` و `margin` اللي استخدمتهم في الكروت؟**  
ج: الـ `padding` هي المسافة الداخلية بين حدود الكارت والمحتوى اللي جواه، والـ `margin` (أو `gap` في Grid/Flex) هي المسافة الخارجية بين الكارت والكروت اللي جنبه.

**س3: ليه استخدمت `minmax(0, 1fr)` بدل `1fr` بس؟**  
ج: لأن `1fr` لوحدها ساعات بتتمدد لو جواها كلمة أو رابط طويل جدًا بدون مسافات (زي رابط الـ URL المزيف)، أما `minmax(0, 1fr)` بتجبر العمود يلتزم بعرضه وما يطلعش بره الشاشة، ومع `overflow-wrap: anywhere` الرابط بينزل سطر جديد بأمان.

**س4: ليه استخدمت `rem` و `clamp()` بدل `px` في الخطوط والمسافات؟**  
ج: الـ `rem` بتتناسب مع إعدادات الخط في متصفح المستخدم (أفضل للـ Accessibility)، والـ `clamp()` بتخلي حجم العنوان يتغير بسلاسة بين الشاشات الصغيرة والكبيرة بدون الحاجة لـ Media Queries كتير.

**س5: إيه فايدة `aria-labelledby` و `aria-hidden="true"` و `scope="col"`؟**  
ج: دي خصائص **Accessibility (إتاحة الوصول)**: `aria-labelledby` بتربط القسم بعنوانه لقارئات الشاشة، `aria-hidden="true"` بتخلي قارئ الشاشة يتجاهل الأيقونات التزيينية، و`scope="col"` بتعرفه إن الخلية دي رأس عمود في الجدول.

**س6: إزاي بتضمن إن تعديلاتك في CSS ما تبوظش صفحات باقي التيم؟**  
ج: كل التنسيقات المشتركة في `global.css` بس، وفي ملفي `safe-internet.css` كل Selector بيبدأ بـ `#safe-internet` فمستحيل يأثر على أي عنصر بره صفحتي.

**س7: إزاي فرّقت بين الصورة الأصلية والمعدّلة في الفوتوشوب بدون ما تبوظ الأصلية؟**  
ج: اشتغلت على الطبقات (**Adjustment Layers**) في ملف `image5-Aboelwafa.psd` بدل التعديل المباشر على طبقة الصورة، فالأصلية فضلت سليمة 100% ونقدر نطفي أو نعدل أي تأثير في أي وقت.
