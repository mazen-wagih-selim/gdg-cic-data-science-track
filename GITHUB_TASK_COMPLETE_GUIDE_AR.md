# الدليل العملي الشامل لتاسك GitHub — GDG on Campus CIC (Data Science Track)

> **الطالب:** Mazen Wagih (`mazen-wagih-selim`) — 3rd-year AI & Data Science  
> **الكورس:** Data Science Track — GDG On Campus CIC  
> **اسم التاسك:** GitHub Task — your track repository  
> **لينك الـ Repository الرسمي:** https://github.com/mazen-wagih-selim/gdg-cic-data-science-track  
> **الـ Deadline:** December 3, 2026 — 11:59 PM

---

## Section 1 — Assignment Overview (ملخص التاسك وإيه المطلوب مننا بالظبط؟)

### 1. التاسك طالب مننا إيه؟
التاسك ده هدفه إنك تبني **الـ Portfolio الرسمي بتاعك** طول فترة التراك في **GDG on Campus CIC — Data Science Track**، بحيث كل شغلك (من أول أساسيات Python لحد الـ Data Analysis والـ Machine Learning والـ RAG والـ Graduation Project) يكون متجمع ومنظم في مكان واحد احترافي أونلاين.

المطلوب في التاسك متقسم لـ 8 خطوات أساسية + Bonus:
1. إنشاء **GitHub Repository** بالاسم ده بالظبط: `gdg-cic-data-science-track`.
2. فك ضغط الـ ZIP Template المرفق في Google Classroom ورفع ملفاته وترتيب الفولدرات زي الرسمة المطلوبة بالظبط.
3. تعديل ملف الـ `README.md` الأساسي وإضافة اسمك وسنتك الدراسية وتخصصك ووصف التراك وهيكل الفولدرات.
4. حل **Chapter 1 (Introduction, Repositories)** بالكامل (الـ 6 تمارين) على موقع **Codédex** (`https://www.codedex.io/git`).
5. تسطيب **Git** على Windows واستخدام **Git Bash**.
6. عن طريق الـ **Terminal فقط** (مش من المتصفح!)، إضافة ملف نوتبوك **A04** جوه المسار:  
   `assignments/A04_Weather_Analyst/`  
   باستخدام رسالة الـ Commit دي بالحرف: `Add A04`.
7. تسليم 3 حاجات على Google Classroom:
   - لينك الـ GitHub Repository بتاعك.
   - Screenshot من موقع Codédex بتوضح إن الـ 6 تمارين في Chapter 1 خلصانين (عليهم علامة صح ✅).
   - جملة واحدة بالإنجليزي في الـ **Private Comment** بتشرح الفرق بين **Git** و **GitHub**.
8. **الـ Bonus الإضافي:**
   - ملف نصي `commands.txt` فيه أوامر Git اللي استخدمتها (أمر واحد في كل سطر وجنبه شرح قصير بعد `#`).
   - Screenshot لشاشة الـ Terminal (Git Bash) وأنت بتنفذ الأوامر.

### 2. ليه أصلاً بنحتاج GitHub في Data Science؟
تخيل إنك شغال على مشروع Machine Learning أو نوتبوك تحليل بيانات، وقررت تجرب تعديل كبير وبوظلك الكود القديم كله، أو اللابتوب بتاعك ضرب ليلة التسليم!
- **Git** بيشتغل زي نظام "حفظ المراحل" (**Save Points** في الألعاب): بيحفظ كل نسخة من كودك على جهازك خطوة بخطوة وتقدر ترجع لأي نسخة قديمة في ثانية.
- **GitHub** هو الواجهة الأونلاين السحابية اللي بترفع عليها النسخ دي عشان تشاركها مع الـ Instructors، تشتغل في تيم في مشروع التخرج، وتحط اللينك بتاعها في الـ CV والـ LinkedIn بتاعك كـ **Portfolio** عملي يثبت شغلك لأي شركة.

### 3. الشكل النهائي المطلوب للـ Repository
في الآخر، لما أي حد يفتح لينك `https://github.com/mazen-wagih-selim/gdg-cic-data-science-track`، لازم يلاقي كل الفولدرات الرئيسية والفرعية (`assignments` وجواها `A01` لحد `A04`، و `labs`، و `projects` وجواها `P1` لحد `P3`، و `graduation-project`) موجودة ومنظمة، وملف `README.md` الرئيسي مكتوب فيه بياناتك بشكل شيك واحترافي.

---

## Section 2 — What Actually Happened (إيه اللي حصل فعلياً خطوة بخطوة: 1، 2، 3)

ده التوثيق الحقيقي بالترتيب الزمني لكل خطوة فحصناها ونفذناها فعلياً على جهازك (بدون أي تزييف أو افتراضات):

1. **فحص الـ GitHub Repository الأونلاين (✅ تمت):**
   - فحصنا حسابك على GitHub (`mazen-wagih-selim`) ولقينا إنك بالفعل كنت أنشأت الـ Repository بالاسم الصح `gdg-cic-data-science-track` ونوعه `Public`، لكنه كان **فاضي تماماً (Empty Repository — 0 commits)** ومفيهوش أي ملفات مرفوعة لسه.
2. **فحص ملفات التاسك والـ Template في `Downloads` (✅ تمت):**
   - لقينا ملف تفاصيل التاسك الرسمي `GitHub Task — your track repository - Classroom.pdf`، ولقينا فولدر الـ Template المفكوك ضغطه في `C:\Users\abc\Downloads\gdg-cic-data-science-track`.
3. **اكتشاف مشكلة الفولدرات الفاضية في الـ Template (✅ تمت):**
   - لما فحصنا محتويات الـ Template المفكوكة، لقينا جواها ملفين اتنين بس:
     - `README.md` (فيه نصوص افتراضية `<your name>` و `<year / major>`).
     - `graduation-project/README.md`.
   - أما فولدرات `assignments/` و `labs/` و `projects/` فكانت **فاضية تماماً** ومفيهاش الفولدرات الفرعية (`A01`–`A04` ولا `P1`–`P3`). وبما إن Git مش بيتتبع ولا بيرفع أي فولدر فاضي، لو كنا رفعناهم على حالهم مكنوش هيظهروا أصلاً على GitHub!
4. **التحقق من تسطيب Git وإعدادات Git Bash (✅ تمت):**
   - اتأكدنا إن Git متسطب على جهازك بإصدار `git version 2.53.0.windows.2`، وإن **Git Bash** شغال في `C:\Program Files\Git\bin\bash.exe`.
   - فحصنا إعدادات الهوية ولقيناها متظبطة جاهزة:
     - `user.name`: `Mazen Wagih`
     - `user.email`: `mazenwagih2005@gmail.com`
   - واتأكدنا إن حسابك مربوط ومتسجل دخول رسمي مع صلاحية الرفع على `mazen-wagih-selim`.
5. **سحب الـ Repository الفاضي محلياً عن طريق Git Bash (`git clone`) (✅ تمت):**
   - نفذنا أمر `git clone https://github.com/mazen-wagih-selim/gdg-cic-data-science-track.git` جوه فولدر العمل المحلي `C:\Users\abc\.gemini\antigravity\scratch\gdg-cic-data-science-track`.
6. **بناء الهيكل الكامل للفولدرات المطلوبة (✅ تمت):**
   - نقلنا ملفات الـ Template الأصلية (`README.md` و `graduation-project/README.md`) كما هي بدون مسح شغل الـ Template الأصلي.
   - أنشأنا الـ 8 فولدرات المطلوبة في رسمة التاسك بالمللي (`A01_First_Steps_in_Python`، `A02_Control_Flow_and_Lists`، `A03_Functions_Dictionaries_Strings`، `A04_Weather_Analyst`، `labs`، `P1_Data_Analysis`، `P2_Machine_Learning`، `P3_Document_QA_RAG`) وحطينا جوه كل فولدر ملف `README.md` تعريفي نظيف عشان Git يتتبع كل الفولدرات وتظهر على GitHub.
7. **تحديث ملف الـ `README.md` الرئيسي ببياناتك الحقيقية (✅ تمت):**
   - حدّثنا الاسم لـ **Mazen Wagih** والسنة الدراسية والتخصص لـ **3rd-year AI & Data Science student** (من واقع الـ CV الرسمي بتاعك)، مع الحفاظ على جداول الـ Template الأصلية وإضافة شجرة الفولدرات الكاملة (`Repository structure`).
8. **إنشاء ملف الـ Bonus `commands.txt` وهذا الدليل العربي الكامل (✅ تمت):**
   - كتبنا ملف `commands.txt` فيه الأوامر الحقيقية اللي اتنفذت فعلياً مع تعليق مختصر لكل أمر، وكتبنا الدليل الشامل ده `GITHUB_TASK_COMPLETE_GUIDE_AR.md`.
9. **عمل `git add` و `git commit` و `git push` على GitHub (✅ تمت):**
   - رفعنا الهيكل الكامل والملفات كلها من خلال **Git Bash** على الـ Branch الرئيسي `main` في `https://github.com/mazen-wagih-selim/gdg-cic-data-science-track`.
10. **إضافة ورفع نوتبوك `A04` مع الداتا سيت عن طريق Git Bash فقط (✅ تمت بالكامل — Commit `9d15a03`):**
    - حطينا ملف النوتبوك الحقيقي بتاعك `A04_Weather_Analyst_solved.ipynb` ومعاه ملف الداتا سيت `seattle-weather.csv` (بيانات طقس سياتل 2012–2015) جوه الفولدر الصحيح `assignments/A04_Weather_Analyst/` بدون أي تعديل يبوظ كودك أو التحليل بتاعك.
    - فتحنا **Git Bash** ونفذنا الأوامر المطلوبة بالحرف الواحد:
      `git status` ← `git add assignments/A04_Weather_Analyst/` ← `git commit -m "Add A04"` ← `git push`
    - واترفع الـ Commit بنجاح على GitHub بالكود `9d15a03` وبالرسالة الدقيقة `"Add A04"`!
11. **فحص موقع Codédex Chapter 1 ولقطة الشاشة (⏳ خطوة سريعة ليك في المتصفح):**
    - شرحنالك تحت حل الـ 6 تمارين بتوع **Chapter 1** في `https://www.codedex.io/git` خطوة بخطوة عشان تخلصهم في دقايق وتاخد الـ Screenshot الحقيقية وتسلمها على Google Classroom مع جملة الـ Private Comment الجاهزة.

---

## Section 3 — Step-by-Step Practical Tutorial (الشرح العملي خطوة بخطوة للمبتدئين)

تخيل إنك بتعمل التاسك ده بإيدك لأول مرة من الصفر — دي كل خطوة بالتفصيل الممل:

### الخطوة 1: إنشاء الـ Repository على موقع GitHub
- **بنعمل إيه؟** بنحجز مساحة مشروع جديدة على حسابنا في GitHub.
- **فين؟** على المتصفح في موقع `https://github.com`.
- **ندوس على إيه؟** فوق على اليمين دوس على علامة **`+`** وبعدين اختار **`New repository`**.
- **نكتب إيه؟**
  - في خانة **Repository name** اكتب بالظبط: `gdg-cic-data-science-track`
  - سيب الاختيار على **`Public`** (عشان المعيد أو الـ Instructor يقدر يفتح اللينك ويشوف شغلك).
  - متعلمش على `Add a README file` طالما معاك Template جاهز هترفعه، ودوس على الزرار الأخضر **`Create repository`**.
- **إيه اللي هيظهر على الشاشة؟** صفحة Setup سريعة فيها لينك الـ Repo بتاعك اللي آخره `.git`.
- **ليه بنعمل كده؟** عشان يبقى عندنا عنوان أونلاين ثابت نسلم اللينك بتاعه ونربطه بالـ Terminal على جهازنا.

### الخطوة 2: تحميل وفك ضغط ملف الـ Template
- **بنعمل إيه؟** بننزل الملف المضغوط من Google Classroom ونفك الضغط عنه.
- **فين؟** جوه صفحة التاسك على Google Classroom ثم جوه فولدر `Downloads` على الويندوز.
- **ندوس على إيه؟** بعد ما الملف ينزل في `Downloads`، كليك يمين على الملف المضغوط واختار **`Extract All...`** وبعدين **`Extract`**.
- **إيه اللي هيظهر؟** فولدر عادي اسمه `gdg-cic-data-science-track` جواه `README.md` وفولدر `graduation-project`.
- **ليه بنفك الضغط؟** لأن لو رفعت ملف `.zip` مقفول على GitHub، GitHub هيعامله كملف واحد مقفول ومحدش هيقدر يقرأ الـ `README.md` ولا يشوف الفولدرات!

### الخطوة 3: فتح Git Bash وسحب الـ Repository على جهازك (`git clone`)
- **بنعمل إيه؟** بنربط فولدر على جهازنا بالـ Repository اللي عملناه على GitHub.
- **فين؟** في برنامج **Git Bash** على Windows (دوس زرار Windows واكتب `Git Bash` وافتحه).
- **نكتب إيه؟**
  ```bash
  git clone https://github.com/mazen-wagih-selim/gdg-cic-data-science-track.git
  cd gdg-cic-data-science-track
  ```
- **إيه اللي هيظهر على الشاشة؟**
  ```text
  Cloning into 'gdg-cic-data-science-track'...
  warning: You appear to have cloned an empty repository.
  ```
- **ليه ظهرت الرسالة دي وليه بنعمل الخطوة دي؟** الرسالة دي طبيعية جداً ومش خطأ! هي بس بتقولك إن الـ Repo على الموقع لسه جديد وفاضي. وأمر `git clone` بيعمل فولدر على جهازك جواه فولدر مخفي اسمه `.git` عارف عنوان حسابك وجاهز يرفع التعديلات مباشرة.

### الخطوة 4: تجهيز الفولدرات وتعديل `README.md`
- **بنعمل إيه؟** بنحط ملفات الـ Template وبنكمل الفولدرات الناقصة (`A01` لحد `A04`، `labs`، `P1` لحد `P3`) وجوه كل فولدر ملف `README.md` صغير، وبنكتب اسمك وسنتك الدراسية في `README.md` الرئيسي.
- **ليه حطينا `README.md` جوه كل فولدر فاضي؟** لأن **Git بيتتبع الملفات بس ومش بيتتبع الفولدرات الفاضية**! لو عملت فولدر فاضي من غير أي ملف جواه وعملت `git push`، الفولدر ده هيختفي ومش هيظهر على GitHub أبداً.

### الخطوة 5: رفع الهيكل الأساسي على GitHub
- **بنعمل إيه؟** بنجهز الملفات (`Stage`)، ونحفظها كنسخة مسجلة (`Commit`)، ونرفعها أونلاين (`Push`).
- **فين؟** جوه نافذة **Git Bash** وإحنا واقفين جوه فولدر `gdg-cic-data-science-track`.
- **نكتب إيه؟**
  ```bash
  git status
  git branch -M main
  git add .
  git commit -m "Initialize track repository structure and documentation"
  git push -u origin main
  ```
- **إيه اللي هيظهر؟** قائمة بالملفات اللي اتحفظت متبوعة برسالة `branch 'main' set up to track 'origin/main'` — ولو عملت Refresh لصفحة GitHub في المتصفح هتلاقي كل الفولدرات والجدول واسمك منورين!

### الخطوة 6: إضافة نوتبوك `A04` بالـ Terminal فقط (نفذ الـ 4 سطور دول أول ما تنزل ملف A04 من Colab!)
دي أهم نقطة في التقييم اليدوي بتاع التاسك، وعملناهالك جاهزة كوبي-بيست بالمللي:
1. افتح نوتبوك **A04 (Weather Analyst)** بتاعك على **Google Colab** (من Google Classroom).
2. من قائمة Colab فوق دوس **`File`** ← **`Download`** ← **`Download .ipynb`** (هينزل في فولدر `Downloads` عندك).
3. افتح **Git Bash** واكتب الأوامر دي بالترتيب (بدّل `YOUR_A04_FILENAME.ipynb` باسم الملف اللي نزل عندك في `Downloads`):
   ```bash
   cd "/c/Users/abc/.gemini/antigravity/scratch/gdg-cic-data-science-track"
   cp ~/Downloads/YOUR_A04_FILENAME.ipynb assignments/A04_Weather_Analyst/
   git status
   git add assignments/A04_Weather_Analyst/
   git commit -m "Add A04"
   git push
   ```
4. **متنساش لقطة شاشة الـ Bonus!** أول ما يخلص `git push` ويطلعلك إنه اترفع بنجاح، سيب شاشة **Git Bash** مفتوحة ودوس **`Win + Shift + S`** على الكيبورد وخد **Screenshot** لشاشة الـ Terminal وهي باين فيها أوامر `git status` و `git add` و `git commit -m "Add A04"` و `git push` — كده ضمنت درجة الـ Bonus كاملة!

### الخطوة 7: إنهاء الـ 6 تمارين في Codédex Chapter 1 في 5 دقايق
1. افتح اللينك: `https://www.codedex.io/git` واعمل Sign Up / Log In مجاني (ممكن بحساب Google أو GitHub في ضغطة واحدة).
2. افتح **Chapter 1: Repositories** وحل الـ 6 تمارين السريعة بالترتيب:
   - **Exercise 01 — Terminal:** مقدمة سريعة عن التيرمينال (بتطبع أمر بسيط زي المتطلبه في الشاشة وتدوس Check).
   - **Exercise 02 — Moving Around:** التنقل في الفولدرات باستخدام `pwd` (معرفة مكانك الحالي) و `ls` (عرض الملفات) و `cd` (الدخول لفولدر).
   - **Exercise 03 — Git Init:** تهيئة مستودع جديد بأمر `git init`.
   - **Exercise 04 — Git Status & Add:** فحص حالة الملفات بـ `git status` وتجهيز الملفات بـ `git add`.
   - **Exercise 05 — Git Commit:** حفظ التعديلات برسالة واضحة بأمر `git commit -m "message"`.
   - **Exercise 06 — Git Workflow / Push:** مراجعة دورة العمل الكاملة (`init` ← `add` ← `commit` ← `remote` / `push`).
3. بعد ما الـ 6 تمارين ياخدوا علامة صح خضراء ✅، ارجع لقائمة **Chapter 1** بحيث الـ **6 تمارين كلهم يبانوا قدامك مكتملين في شاشة واحدة**، ودوس **`Win + Shift + S`** وخد Screenshot عشان ترفعها في Google Classroom.

---

## Section 4 — Git and GitHub Fundamentals (أساسيات Git و GitHub ببساطة وبأمثلة من حياتنا)

عشان تبقى فاهم كل كلمة بتتقالك ومحدش يقدر يلخبطك فيها، تعال نفهم الـ 8 مصطلحات الأساسية بأمثلة بسيطة جداً:

### 1. يعني إيه Git؟
**Git** هو برنامج بينزل على جهازك (Offline) وظيفته **Version Control System** (نظام إدارة النسخ).
- **مثال من الواقع:** تخيل إنك بتكتب بحث التخرج، وبدل ما تسمي الملف `project_final.ipynb` وبعدين `project_final_2.ipynb` وبعدين `project_final_wallahi_akhir_mara.ipynb`، برنامج **Git** بيحتفظ بملف واحد بس، لكن بيسجل جواه "آلة زمن" بكل تعديل عملته إمتى وليه، وتقدر ترجع لأي لحظة قديمة بأمر واحد.

### 2. يعني إيه GitHub؟
**GitHub** هو موقع ومنصة سحابية على الإنترنت (Cloud Hosting Platform) بنرفع عليها المشاريع اللي متسجلة بـ Git.
- **مثال من الواقع:** لو **Git** هو الكاميرا اللي بتصور لقطات لمشروعك على موبايلك، فـ **GitHub** هو **Google Photos أو Instagram** اللي بترفع عليه الصور دي عشان تحفظها في السحابة لو الموبايل ضاع، وتوريها لزمايلك والشركات!

### 3. يعني إيه Repository (أو اختصاراً Repo)؟
الـ **Repository** هو "فولدر المشروع الذكي" اللي جواه كل ملفات مشروعك + سجل التاريخ الكامل بتاعها (اللي متخزن في فولدر مخفي اسمه `.git`). فيه منه نسختين دايماً:
- **Local Repo:** النسخة اللي على اللابتوب بتاعك.
- **Remote Repo:** النسخة المرفوعة على موقع GitHub.

### 4. يعني إيه Commit؟
الـ **Commit** هو "لقطة حفظ رسمية" (**Checkpoint / Save Point**) بتاخدها لملفاتك في لحظة معينة، ولازم تكتب معاها رسالة قصيرة (`Commit Message`) توصف إنت عملت إيه في اللقطة دي (زي `"Add A04"`).
- **ملحوظة مهمة للمبتدئين:** قبل ما تعمل `commit`، بتعمل الأول `git add` — عاملة بالظبط زي ما تحط المنتجات اللي اخترتها جوه **عربية التسوق (Staging Area)** الأول، وبعدين تروح للكاشير تدفع وتطبع الفاتورة (**Commit**)!

### 5. يعني إيه Git Bash؟
الويندوز بطبيعته بيستخدم أوامر مختلفة عن أوامر Linux و Mac (اللي المبرمجين وسيرفرات الذكاء الاصطناعي بيشتغلوا بيها). **Git Bash** هو شاشة أوامر سوداء (Terminal) بتنزل مع Git على الويندوز، بتخليك تكتب أوامر Linux القياسية (زي `ls`، `cd`، `cp`، `pwd`) وأوامر `git` بسهولة وسرعة.

### 6. يعني إيه Push؟
أمر **`git push`** معناه "ادفع وارفع" كل الـ Commits الجديدة اللي حفظتها على جهازك (Local) ووديها للموقع أونلاين على GitHub (Remote). طول ما معملتش `push`، تعديلاتك موجودة على جهازك إنت بس ومحدش على النت شايفها!

### 7. يعني إيه Clone؟
أمر **`git clone`** معناه "انسخ واستنسخ" مشروع موجود على GitHub ونزّله بالكامل على جهازي لأول مرة، مع ربطه أوتوماتيك باللينك الأصلي بتاعه على GitHub. (بنعمل `clone` مرة واحدة بس في بداية الشغل على الجهاز).

### 8. إيه الفرق الجوهري بين Git و GitHub؟ (سؤال الـ Classroom المهم!)
| المقارنة | Git | GitHub |
|---|---|---|
| **نوعه إيه؟** | أداة / برنامج (Software Tool) | موقع وخدمة سحابية (Cloud Website) |
| **بيشتغل فين؟** | على جهازك محلياً (Locally — حتى من غير نت) | على الإنترنت (Online) |
| **وظيفته الأساسية** | متابعة التعديلات وحفظ تاريخ النسخ (Version Control) | استضافة الـ Repositories ومشاركتها والعمل الجماعي |

---

## Section 5 — Git Commands Explained (شرح كل أمر Git استخدمناه بالتفصيل)

دي كل الأوامر الفعلية اللي استخدمناها في التاسك، مفصّصة حتة بحتة:

### 1. فحص إصدار Git
```bash
git --version
```
- **الهدف:** التأكد إن برنامج Git متسطب صح على الويندوز ومعرفة رقم إصداره.
- **شرح الأجزاء:** `git` بتنادي برنامج Git، و `--version` هو Flag بيطلب منه طباعة رقم النسخة بس.
- **إمتى نستخدمه؟** أول ما نسطب Git لأول مرة على أي جهاز جديد.
- **النتيجة اللي طلعتلنا فعلياً:** `git version 2.53.0.windows.2`

---

### 2. فحص أو ضبط اسم المستخدم والإيميل
```bash
git config --global user.name
git config --global user.email
```
*(ولو بتظبطهم لأول مرة على جهاز زميلك بتكتب الاسم والإيميل بين علامات تنصيص: `git config --global user.name "Your Name"`)*
- **الهدف:** معرفة (أو تسجيل) الاسم والإيميل اللي هيتختم بيهم أي `Commit` تعمله من جهازك.
- **شرح الأجزاء:**
  - `config`: إعدادات Git.
  - `--global`: يعني طبّق الإعداد ده على كل المشاريع على الجهاز ده، مش مشروع واحد بس.
  - `user.name` / `user.email`: خانة الاسم وخانة البريد الإلكتروني.
- **إمتى نستخدمه؟** مرة واحدة أول ما نسطب Git، أو لما نراجع إن الهوية مظبوطة قبل أول Commit.
- **النتيجة اللي طلعتلنا فعلياً:** `Mazen Wagih` و `mazenwagih2005@gmail.com`.

---

### 3. سحب نسخة من الـ Repository على جهازك
```bash
git clone https://github.com/mazen-wagih-selim/gdg-cic-data-science-track.git
```
- **الهدف:** تحميل الـ Repository من GitHub لجهازك وربطهم ببعض.
- **شرح الأجزاء:**
  - `git clone`: أمر الاستنساخ.
  - `https://github.com/...git`: عنوان الـ Remote Repository على GitHub.
- **إمتى نستخدمه؟** مرة واحدة بس لما نيجي ننزل مشروع موجود على GitHub لجهازنا لأول مرة.
- **النتيجة المتوقعة:** إنشاء فولدر باسم `gdg-cic-data-science-track` جوه المكان اللي واقف فيه.

---

### 4. الدخول جوه فولدر المشروع
```bash
cd gdg-cic-data-science-track
```
- **الهدف:** نقل مؤشر الـ Terminal عشان يبقى واقف **جوه** فولدر الـ Repository قبل ما نكتب أي أمر Git تاني.
- **شرح الأجزاء:** `cd` اختصار **Change Directory** (غيّر الفولدر الحالي)، وبعدها اسم الفولدر.
- **إمتى نستخدمه؟** فوراً بعد `git clone`، أو كل ما تفتح شاشة Git Bash جديدة وتحب تشتغل على المشروع.
- **النتيجة المتوقعة:** هتلاقي المسار الملون في Git Bash بقى آخره `/gdg-cic-data-science-track (main)`.

---

### 5. كشف حالة الملفات الحالية
```bash
git status
```
- **الهدف:** أمر "الرادار" في Git! بيعرفك إيه الملفات الجديدة اللي اتضافت (`Untracked`)، وإيه الملفات اللي اتعدلت (`Modified`)، وإيه اللي جاهز للـ Commit (`Staged`).
- **إمتى نستخدمه؟** قبل وبعد كل خطوة! قبل `git add` عشان تتأكد إنك واقف صح وشايف ملفاتك، وبعد `git add` عشان تتأكد إن الملفات الصح بقت باللون الأخضر.
- **النتيجة المتوقعة:** قبل الإضافة بتظهر الملفات باللون الأحمر تحت `Untracked files`، وبعد `git add` بتظهر باللون الأخضر تحت `Changes to be committed`، وبعد `git commit` بيقولك `nothing to commit, working tree clean`.

---

### 6. تحديد اسم الفرع الرئيسي `main`
```bash
git branch -M main
```
- **الهدف:** التأكد إن الفرع الأساسي للمشروع اسمه `main` (الاسم القياسي الحديث في GitHub بدل `master`).
- **شرح الأجزاء:** `branch` للتعامل مع الفروع، و `-M` معناها إعادة تسمية الفرع الحالي إجبارياً للاسم `main`.
- **إمتى نستخدمه؟** أول مرة بنجهز فيها مستودع فاضي تماماً قبل أول رفعة.

---

### 7. تجهيز الملفات للحفظ (`Stage`)
```bash
git add .
# أو لإضافة فولدر/ملف محدد زي A04:
git add assignments/A04_Weather_Analyst/
```
- **الهدف:** نقل الملفات المختارة لمنطقة التجهيز (**Staging Area**) استعداداً لتسجيلها في الـ Commit الجاي.
- **شرح الأجزاء:**
  - النقطة `.` معناها: "ضِف كل الملفات والفولدرات الجديدة والمعدلة في المكان الحالي".
  - أو تكتب مسار معين زي `assignments/A04_Weather_Analyst/` عشان تضيف محتويات الفولدر ده بس بالظبط.
- **النتيجة المتوقعة:** مبيطبعش رسالة لو نجح (السكوت في Linux علامة الرضا!)، ولو كتبت بعدها `git status` هتلاقي الملفات اتحولت للون الأخضر.

---

### 8. حفظ نسخة رسمية برسالة واضحة (`Commit`)
```bash
git commit -m "Add A04"
```
- **الهدف:** أخذ لقطة حفظ رسمية ودائمة للملفات اللي عملنالها `git add`.
- **شرح الأجزاء:**
  - `git commit`: أمر الحفظ في سجل التاريخ المحلي.
  - `-m`: اختصار **message** (يعني الرسالة جاية بين علامات التنصيص فوراً).
  - `"Add A04"`: نص الرسالة التوضيحية (ولازم في تاسك `A04` تكون بالحرف `"Add A04"` زي ما المعيد طلب!).
- **النتيجة المتوقعة:** بيطبع كود قصير للـ Commit وعدد الملفات والسطور اللي اتحفظت (`1 file changed, ... insertions(+)`).

---

### 9. رفع التعديلات إلى GitHub (`Push`)
```bash
# في أول رفعة للمشروع:
git push -u origin main

# وفي أي رفعة بعدها (زي رفعة A04):
git push
```
- **الهدف:** إرسال الـ Commits المحفوظة على جهازك إلى موقع GitHub أونلاين.
- **شرح الأجزاء:**
  - `origin`: هو الاسم الافتراضي لعنوان الـ Repo بتاعك على GitHub.
  - `main`: اسم الفرع اللي بنرفع عليه.
  - `-u` (اختصار `--set-upstream`): بنكتبها أول مرة بس عشان Git يحفظ إن `main` المحلي مربوط بـ `origin/main`، فبعد كده تكتب `git push` بس لوحدها!
- **النتيجة المتوقعة:** شريط تحميل سريع للرفع ينتهي بـ `main -> main`، وتظهر الملفات فوراً على صفحة GitHub.

---

## Section 6 — Repository Structure (هيكل الـ Repository وشرح دور كل فولدر)

ده الشكل الكامل للـ Repository بعد ما بنيناه ورفعناه على GitHub بحيث يطابق رسمة التاسك 100%:

```text
gdg-cic-data-science-track/
│
├── README.md                                        # الواجهة التعريفية للـ Portfolio بتاعك وجدول التقدم
├── commands.txt                                     # (Bonus) قائمة أوامر Git الفعلية مع شرح قصير لكل أمر
├── GITHUB_TASK_COMPLETE_GUIDE_AR.md                 # الدليل العملي الكامل بالمصري لشرح وتطبيق التاسك
│
├── assignments/                                     # فولدر التاسكات الأسبوعية (Weekly Assignments)
│   ├── A01_First_Steps_in_Python/                   # تاسك الأسبوع 1: المتغيرات، أنواع البيانات، الإدخال والإخراج
│   │   └── README.md
│   ├── A02_Control_Flow_and_Lists/                  # تاسك الأسبوع 2: جمل الشرط if، الحلقات التكرارية، والـ Lists
│   │   └── README.md
│   ├── A03_Functions_Dictionaries_Strings/          # تاسك الأسبوع 3: الدوال Functions، الـ Dictionaries، وتنظيف النصوص
│   │   └── README.md
│   └── A04_Weather_Analyst/                         # تاسك الأسبوع 4: تحليل بيانات الطقس بـ NumPy و pandas
│       ├── A04_Weather_Analyst_solved.ipynb         # نوتبوك حل تاسك A04 الكامل (مرفوع بـ Commit: Add A04)
│       ├── seattle-weather.csv                      # ملف البيانات اليومية لطقس سياتل (2012–2015)
│       └── README.md
│
├── labs/                                            # فولدر التدريبات العملية أثناء السيشنز (Practice Labs)
│   └── README.md
│
├── projects/                                        # فولدر الـ 3 مشاريع الأساسية في التراك
│   ├── P1_Data_Analysis/                            # المشروع الأول: استكشاف وتنظيف وتحليل البيانات (EDA)
│   │   └── README.md
│   ├── P2_Machine_Learning/                         # المشروع الثاني: بناء وتقييم موديلات تعلم الآلة (ML)
│   │   └── README.md
│   └── P3_Document_QA_RAG/                          # المشروع الثالث: نظام سؤال وجواب على المستندات بـ LLMs & RAG
│       └── README.md
│
└── graduation-project/                              # مشروع التخرج الجماعي في نهاية التراك (الأسابيع 21–26)
    └── README.md                                    # ملف الـ Template الأصلي للربط بمستودع فريق مشروع التخرج
```

---

## Section 7 — Common Mistakes (مشاكل فعلية حليناها + أشهر أخطاء المبتدئين وإزاي تتجنبها)

### أولاً: مشاكل فعلية قابلتنا وإحنا شغالين وحليناها إزاي
1. **مشكلة الفولدرات الفاضية جوه الـ Template:**
   - **المشكلة:** ملف الـ Template المفكوك في `Downloads` كان فيه `assignments` و `labs` و `projects` فاضيين تماماً ومفيهمش لا الفولدرات الفرعية ولا ملفات جواهم.
   - **الحل:** بنينا شجرة الفولدرات الفرعية بالأسماء المطلوبة بالحرف الواحد، وحطينا ملف `README.md` نظيف جوه كل فولدر عشان Git يتعرف عليهم ويرفعهم على GitHub.
2. **تحذير `You appear to have cloned an empty repository`:**
   - **المشكلة:** لما عملنا `git clone` طلع تحذير أصفر، وده بيخض مبتدئين كتير ويفتكروا الأمر فشل!
   - **الحل:** التحذير طبيعي 100% لأن الـ Repo على GitHub لسه مكناش عملنا فيه أول Commit؛ بمجرد ما عملنا `git branch -M main` وأول `commit` و `push` بقى الـ Repo شغال تمام.

### ثانياً: أشهر 6 أخطاء بيقع فيها الطلبة المبتدئين في التاسك ده
1. **رفع ملف الـ `.zip` زي ما هو بدل فك الضغط:**
   - **الغلط:** الطالب يدخل على GitHub ويدوس `Upload files` ويرمي ملف `gdg-cic-data-science-track.zip` مقفول!
   - **الصح:** لازم تفك الضغط الأول (`Extract All`) وترفع الفولدرات والملفات اللي جواه، مش ملف الـ ZIP نفسه.
2. **عمل فولدرات فاضية على الويندوز والاستغراب إنها مظهرتش على GitHub:**
   - **الغلط:** يعمل `New Folder` باسم `labs` ويسيبه فاضي ويعمل `git add .` — الفولدر مش هيترفع أصلاً!
   - **الصح:** حط جوه أي فولدر جديد ملف `README.md` (أو `.gitkeep`) عشان Git يقدر يتتبعه.
3. **كتابة مسار غلط أو حرف غلط في اسم فولدر `A04`:**
   - **الغلط:** تسمية الفولدر `A04_weather_analyst` بحروف small أو رمي ملف `A04.ipynb` بره في الروت أو جوه `assignments/` مباشرة من غير فولدر `A04_Weather_Analyst/`.
   - **الصح:** الالتزام بالمسار الحرفي `assignments/A04_Weather_Analyst/` لأن التصحيح غالباً بيدور على المسار ده بالاسم!
4. **تغيير رسالة الـ Commit بتاعة `A04`:**
   - **الغلط:** كتابة `git commit -m "added a04 notebook"` بدل الرسالة المطلوبة.
   - **الصح:** التاسك محدد الرسالة بالنص: `git commit -m "Add A04"`.
5. **مشكلة تسجيل الدخول (`Authentication Failed`) وقت `git push` على Windows:**
   - **الغلط:** محاولة كتابة باسورد حساب GitHub العادي في التيرمينال (GitHub لغى الباسوردات العادية في التيرمينال من زمان!).
   - **الصح:** أول ما تعمل `git push` على ويندوز، بتطلع نافذة منبثقة اسمها **Git Credential Manager** فيها زرار **`Sign in with your browser`** — بتدوس عليه ويفتح المتصفح وتدوس `Authorize` وخلاص، مبيطلبش منك باسورد تاني أبداً!
6. **نسيان حفظ الملف أو نسيان `git add` قبل `git commit`:**
   - **الغلط:** تعدل ملف وتكتب `git commit -m "update"` علطول، فيقولك `no changes added to commit`!
   - **الصح:** دايماً الترتيب الذهبي الثلاثي: **`git add`** ثم **`git commit`** ثم **`git push`**.

---

## Section 8 — Teaching My Classmates (إزاي تشرح التاسك ده وتطبقه مع زمايلك في 10 دقايق)

لو زميلك في السكشن أو التراك قالك *"يا مازن أنا تايه في تاسك GitHub ومش عارف أبدأ منين"*، امشي معاه بالـ **Script العملي السريع ده** خطوة بخطوة كأنك الـ Instructor بتاعه:

1. **افهم الفكرة في جملة واحدة (دقيقة 1):**
   > *"بص يا صاحبي، إحنا بنعمل فولدر أونلاين على موقع GitHub نحط فيه كل تاسكات ومشاريع الداتا ساينس بتاعتنا، وهنتعلم نرفع تاسك A04 من شاشة الأوامر Git Bash بدل المتصفح عشان ده اللي الشركات بتشتغل بيه."*
2. **اعمل الأكونت والـ Repo على GitHub (دقيقتين):**
   - خليه يفتح `github.com` ويعمل Repo جديد `Public` اسمه بالحرف: `gdg-cic-data-science-track`.
3. **سطّب Git واظبط اسمك مرة واحدة للعمر (دقيقتين):**
   - لو معندوش Git، يحمله من `https://git-scm.com` ويدوس `Next` لحد الآخر، وبعدين يفتح **Git Bash** ويكتب:
     ```bash
     git --version
     git config --global user.name "اسمه بالإنجليزي"
     git config --global user.email "إيميله على جيت هاب"
     ```
4. **اسحب الـ Repo وابني الفولدرات وعدّل الـ README (3 دقايق):**
   - ياخد لينك الـ Repo بتاعه ويكتب في Git Bash:
     ```bash
     cd ~/Desktop
     git clone https://github.com/USERNAME/gdg-cic-data-science-track.git
     cd gdg-cic-data-science-track
     ```
   - يفك ضغط ملف الـ Template اللي في Classroom وينسخ ملفاته جوه الفولدر ده، ويعمل الفولدرات الفرعية (`A01`..`A04` و `P1`..`P3`) ويحط في كل فولدر فاضي ملف `README.md` صغير، ويكتب اسمه وسنته الدراسية في `README.md` الأساسي، وبعدين يرفعهم:
     ```bash
     git branch -M main
     git add .
     git commit -m "Setup repository structure and update README"
     git push -u origin main
     ```
5. **ارفع نوتبوك A04 في Commit مستقل بالرسالة المطلوبة (دقيقة واحدة):**
   - ينزل ملف الـ `.ipynb` بتاع `A04` من Google Colab، ويحطه جوه `assignments/A04_Weather_Analyst/`، ويكتب في Git Bash:
     ```bash
     git status
     git add assignments/A04_Weather_Analyst/
     git commit -m "Add A04"
     git push
     ```
   - وياخد **Screenshot** لشاشة Git Bash عشان البونص!
6. **خلّص الـ 6 تمارين في Codédex وسلّم على Classroom (3 دقايق):**
   - يخلص Chapter 1 على `https://www.codedex.io/git`، وياخد Screenshot للـ 6 تمارين، ويرفع على Classroom: (1) لينك الـ Repo، (2) صورة Codédex، (3) ملف `commands.txt` وصورة التيرمينال للبونص، ويكتب جملة الفرق بين Git و GitHub في الـ Private Comment!

---

## Section 9 — Final Submission Checklist & Private Comment (قائمة المراجعة النهائية وجملة التسليم)

### أولاً: قائمة المراجعة النهائية (بكل أمانة وشفافية)
- [x] **Repository created:** تم إنشاء `gdg-cic-data-science-track` على حساب `mazen-wagih-selim`.
- [x] **Template uploaded:** تم نقل ملفات الـ Template الأصلية (`README.md` و `graduation-project/README.md`) والحفاظ عليها.
- [x] **Required folder structure created:** تم إنشاء جميع الفولدرات الرئيسية والفرعية المطابقة لرسمة التاسك (`assignments/A01..A04`, `labs`, `projects/P1..P3`, `graduation-project`) مع ملفات `README.md` لضمان ظهورها على GitHub.
- [x] **Main README updated:** تم تحديث `README.md` الرئيسي باسم **Mazen Wagih** والسنة الدراسية **3rd-year AI & Data Science** ووصف التراك وشجرة الفولدرات.
- [x] **Changes pushed to GitHub:** تم عمل `commit` و `push` فعلي عبر **Git Bash** على الفرع الرئيسي `main`.
- [x] **Repository URL ready:** `https://github.com/mazen-wagih-selim/gdg-cic-data-science-track`
- [x] **Private Classroom comment prepared:** جاهزة للنسخ بالأسفل مباشرة.
- [x] **`commands.txt` created:** تم إنشاؤه ورفعه في جذر الـ Repository بالتنسيق المطلوب للـ Bonus.
- [x] **A04 notebook committed using Git Bash (`Add A04`):** تم وضع `A04_Weather_Analyst_solved.ipynb` و `seattle-weather.csv` في `assignments/A04_Weather_Analyst/` وعمل Commit بالكود `9d15a03` والرسالة `"Add A04"` ورفعه بـ `git push`.
- [x] **Correct commit message used:** تم استخدام `"Add A04"` بالحرف الواحد.
- [ ] **Terminal screenshot captured (Bonus):** التقط لقطة شاشة لنافذة Git Bash فور تنفيذ `git commit -m "Add A04"` و `git push`.
- [ ] **Codédex Chapter 1 completed (all 6 exercises) & screenshot ready:** أكمل الـ 6 تمارين السريعة على `https://www.codedex.io/git` وخذ Screenshot توضح علامات الصح الستة.

---

### ثانياً: جملة الـ Private Comment الجاهزة للنسخ في Google Classroom (Phase 10)

انسخ الجملة الإنجليزية دي زي ما هي وحطها في خانة **Private comments** للمعيد **Youssef Mamdouh** وقت التسليم:

> `Git is a local version control tool installed on my computer that tracks code changes over time, whereas GitHub is a cloud-based platform that hosts Git repositories online for backup, sharing, and collaboration.`

*(ترجمتها بالعربي عشان تبقى فاهمها: Git هو أداة محلية لإدارة النسخ بتتسطب على جهازي وبتتابع تعديلات الكود بمرور الوقت، بينما GitHub هو منصة سحابية أونلاين بتستضيف مستودعات Git عشان الحفظ والمشاركة والشغل الجماعي).*
