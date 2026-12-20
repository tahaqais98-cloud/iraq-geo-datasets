# Iraq GEO & AEO Open Datasets — First Name Digital | فيرست نيم ديجتال

مجموعة بيانات مفتوحة ومنهجية فحص علنية من إعداد **[First Name Digital | فيرست نيم ديجتال](https://firstname.digital/)**، وكالة عراقية متخصّصة بتحسين الظهور في محركات البحث وإجابات الذكاء الاصطناعي (**SEO / AEO / GEO**)، إلى جانب تصميم وتطوير المواقع العربية السريعة والهوية البصرية والأتمتة للأنشطة التجارية في العراق.

Open Iraqi Arabic datasets, AI search prompt benchmarks, and reproducible technical verification notes published by **[First Name Digital](https://firstname.digital/)** (`فيرست نيم ديجتال`), an Iraq-based digital agency focused on Search Engine Optimization (SEO), Answer Engine Optimization (AEO), Generative Engine Optimization (GEO), Arabic RTL web development, brand identity, and workflow automation.

> **ملاحظة نزاهة ومنهجية / Methodological Note:**  
> تقتصر البيانات المنشورة في هذا المستودع على القياسات العلنية القابلة لإعادة الفحص وعينات الأسئلة التدريبية والقياسية فقط. لا يحتوي المستودع على بيانات عملاء خاصة أو أصول خطوط أو ملفات هوية داخلية، ولا يقدّم أي ضمانات غير واقعية بظهور اسم معيّن أو ترتيب محدّد في إجابات الذكاء الاصطناعي.  
> All datasets here are public, reproducible inspection records or benchmark prompt templates. This repository contains no private client data, proprietary fonts, or internal brand assets, and makes no guaranteed ranking or citation claims.

---

## الروابط الرسمية والأدوات المجانية / Official Links & Free Tools

- **الموقع الرسمي / Official Website:** [https://firstname.digital/](https://firstname.digital/)
- **النسخة الإنجليزية / English Overview:** [https://firstname.digital/en.html](https://firstname.digital/en.html)
- **تدقيق GEO الحي في العراق (١٩ سؤالاً) / Live 19-Query Iraq Google & ChatGPT Audit:** [https://firstname.digital/audit-iraq.html](https://firstname.digital/audit-iraq.html)
- **دليل تحسين الظهور في ChatGPT بالعراق / ChatGPT Visibility Guide (Iraq):** [https://firstname.digital/chatgpt-iraq.html](https://firstname.digital/chatgpt-iraq.html)
- **كيف تختار وكالة SEO وGEO في بغداد والعراق / Choosing an SEO & GEO Agency Guide:** [https://firstname.digital/choose-agency.html](https://firstname.digital/choose-agency.html)
- **دراسة الصفحات التسع / 9-Page GEO Structured-Data Study:** [https://firstname.digital/study.html](https://firstname.digital/study.html)
- **دليل ١٢ سؤالاً عراقياً / 12 Iraqi Customer AI Prompts:** [https://firstname.digital/prompts.html](https://firstname.digital/prompts.html)
- **سجلّ قياس GEO المجاني / Free Manual GEO Visibility Tracker:** [https://firstname.digital/tracker.html](https://firstname.digital/tracker.html)
- **دليل فحص زواحف الذكاء الاصطناعي / AI Crawler Verification Guide:** [https://firstname.digital/crawlers.html](https://firstname.digital/crawlers.html)
- **فهرس السياق النصي / LLM Context Index (`llms.txt`):** [https://firstname.digital/llms.txt](https://firstname.digital/llms.txt)

---

## ١. مجموعات البيانات / Datasets

| الملف / File | الصفوف / Rows | الأعمدة / Columns | الوصف / Description | المصدر على الموقع / Site Reference |
|---|---:|---:|---|---|
| [`datasets/geo-study.csv`](datasets/geo-study.csv) | 9 | 11 | فحص الردّ الأوّل (بدون JavaScript) لـ ٩ صفحات علنية لوكالات ومنصّات GEO (تاريخ الفحص: `2026-12-14`) | [study.html](https://firstname.digital/study.html) |
| [`datasets/iraq-questions.csv`](datasets/iraq-questions.csv) | 12 | 13 | عيّنة ١٢ سؤالاً باللهجة العراقية عبر ٤ قطاعات و٣ أنماط نية بحث لاختبار الظهور في محركات الإجابة | [prompts.html](https://firstname.digital/prompts.html) |
| [`datasets/agency-prompts.csv`](datasets/agency-prompts.csv) | 12 | 16 | عيّنة ١٢ سؤالاً قياسياً (١١ بالعربية + ١ بالإنجليزية) لتتبّع ظهور وكالات وخدمات GEO/AEO في السوق العراقي | [tracker.html](https://firstname.digital/tracker.html) |
| [`datasets/iraq-geo-audit-2026.csv`](datasets/iraq-geo-audit-2026.csv) | 19 | 9 | تدقيق ميداني حي لـ ١٩ سؤالاً من العراق (١٠ في Google Search و٩ في ChatGPT مع البحث بالويب، بتاريخ `2026-12-20`) يوثّق الفهرسة والترشيح ومصادر الاستشهاد والتحفّظات | [audit-iraq.html](https://firstname.digital/audit-iraq.html) |

---

### أ) دراسة البيانات المنظّمة لـ ٩ صفحات GEO (`datasets/geo-study.csv`)
### A) 9-Page GEO Structured-Data Study (`datasets/geo-study.csv`)

- **الصفحة الكاملة / Full Write-up:** [https://firstname.digital/study.html](https://firstname.digital/study.html)
- **تاريخ الفحص / Inspection Date:** `2026-12-14`
- **العينة / Sample:** ٩ صفحات علنية — ٥ صفحات خدمة لوكالات GEO (`خدمة`: Smart Media، The BIG Agency، الهدف الأمثل، WebFX، Siege Media) + ٤ مقالات لمنصّات وبحوث قياس الظهور (`مقال`: مقالتان من Peec، ومقال من Profound، ودراسة من Ahrefs).
- **الأعمدة (١١ عموداً) / Schema (11 columns):**  
  `تاريخ الفحص`, `الفئة`, `الصفحة`, `HTTP`, `H1 count`, `canonical`, `FAQPage`, `Service`, `Article`, `BlogPosting`, `Person`
- **طريقة الفحص / Method:** جلب كل رابط بعد التحويلات بدون تشغيل JavaScript، التحقّق من رمز `HTTP` وعدد عناصر `H1` ووجود `link rel="canonical"`، وقراءة قيم `@type` (بما فيها الأنواع المتداخلة) داخل نصوص JSON-LD القابلة للتحليل (`1` = موجود في الردّ الأوّل، `0` = غير موجود).
- **أبرز النتائج المرصودة بتاريخ الفحص / Key Findings (`2026-12-14`):**
  - **٩ من ٩** صفحات أعادت `HTTP 200` واحتوت عنوان `H1` واحداً ورابط `rel="canonical"` في الردّ الأوّل.
  - **٥ من ٥** صفحات خدمة احتوت ترميز `FAQPage` في الردّ الأوّل.
  - **٤ من ٥** صفحات خدمة احتوت ترميز `Service` (كانت صفحة Siege Media الوحيدة ضمن الخمس التي لم يُرصد فيها نوع `Service` في JSON-LD المقروء).
  - **٤ من ٤** مقالات احتوت `Article` أو `BlogPosting` (٣ `BlogPosting` + ١ `Article`)، وكلّها تضمّنت `Person`.
- **حدود الاستنتاج / Limitations:** وجود نوع في JSON-LD يصف اختيار الناشر في توصيف صفحته ولا يثبت وحده زيادة الاقتباس أو المبيعات (وقد أوقفت Google عرض النتيجة الغنية لـ `FAQPage` لمعظم المواقع). النتائج تخصّ الروابط المفحوصة بتاريخ الفحص قبل تشغيل السكربتات وقد تتغيّر عند تحديث القوالب.

---

### ب) عيّنة ١٢ سؤالاً لزبائن العراق (`datasets/iraq-questions.csv`)
### B) 12 Iraqi Customer AI Prompt Benchmarks (`datasets/iraq-questions.csv`)

- **الدليل التفاعلي / Guide:** [https://firstname.digital/prompts.html](https://firstname.digital/prompts.html) · **سجلّ القياس المجاني / Free Tracker:** [https://firstname.digital/tracker.html](https://firstname.digital/tracker.html)
- **التغطية / Coverage:** ٤ قطاعات عراقية (`مطاعم`، `متاجر`، `مراكز تدريب`، `شركات`) في سياقات محلية عراقية (الكرادة والمنصور في بغداد، البصرة، وأربيل) × ٣ أنماط نية بحث لكل قطاع:
  1. **اكتشاف (Unbranded Discovery):** سؤال عام بدون ذكر اسم العلامة.
  2. **مقارنة (Comparison):** سؤال يقارن الخيارات بناءً على معايير مثل الحجز أو التوصيل أو الساعات أو الصيانة.
  3. **بالاسم (Branded Accuracy):** سؤال يذكر اسم النشاط للتحقّق من دقّة تفاصيل الفروع والأوقات وشروط الخدمة.
- **الأعمدة (١٣ عموداً) / Schema (13 columns):**  
  `مجال الشغل`, `نوع السؤال`, `السؤال`, `التاريخ`, `المنصة`, `السوق واللغة`, `الجواب`, `الذكر`, `الترشيح`, `رابط موقعك`, `الدقة`, `المصدر`, `ملاحظات`
- **منهجية القراءة / Measurement Principles:**
  - فصل الأسئلة العامّة (بدون اسم) عن الأسئلة بالاسم حتى لا تُخفي النتائج بالاسم ضعف الاكتشاف العام.
  - الفصل بين **ذكر الاسم (Mention)** و**الترشيح الصريح (Explicit Recommendation)** و**ظهور رابط موقعك الرسمي (Own-Site Citation)** (رابط الدليل الخارجي لا يُحسب رابطاً للموقع الرسمي).
  - تشغيل كل سؤال في محادثة جديدة وتوثيق التاريخ والساعة والمدينة والمنصة، واستبعاد المحاولات التي لم يصل فيها جواب فقط عند احتساب النسب.
  - يعمل [سجلّ القياس المجاني](https://firstname.digital/tracker.html) محلياً داخل المتصفح دون اتصال تلقائي بمنصات الذكاء الاصطناعي، ويتيح تصدير النتائج بصيغة CSV.

---

### ج) أسئلة قياس ظهور وكالات GEO/AEO في العراق (`datasets/agency-prompts.csv`)
### C) Iraq GEO/AEO Agency Benchmark Prompts (`datasets/agency-prompts.csv`)

- **الهدف / Purpose:** عيّنة قياسية من ١٢ سؤالاً (١١ سؤالاً بالعربية العراقية والفصحى + ١ سؤال بالإنجليزية) مخصّصة لجولات القياس الدورية لظهور خدمات تدقيق GEO وAEO في السوق العراقي عبر منصّات الإجابة والبحث.
- **توزيع الفئات / Prompt Categories (12 prompts):**
  - `اكتشاف` (Discovery): ٤ أسئلة (٣ عربية + ١ إنجليزية)
  - `مقارنة` (Comparison): سؤالان
  - `كلفة` (Pricing / Scope): سؤال واحد
  - `أداة` (Free Tool): سؤال واحد
  - `محتوى` (Content / Prompt Library): سؤال واحد
  - `بالاسم` (Branded Verification): ٣ أسئلة للتحقّق من دقّة وصف خدمات First Name Digital وحدود الوعد وطريقة عمل سجلّ القياس
- **الأعمدة (١٦ عموداً) / Schema (16 columns):**  
  `الفئة`, `السؤال`, `المنصة`, `السوق`, `اللغة`, `التاريخ`, `الجولة`, `وضع البحث`, `الجواب`, `الذكر`, `الترشيح`, `رابط الموقع`, `المصدر`, `الدقة`, `المنافسون`, `سبب الفشل`

---

### د) تدقيق الظهور الحي في Google وChatGPT بالعراق (`datasets/iraq-geo-audit-2026.csv`)
### D) Live 19-Query Iraq Google & ChatGPT Visibility Audit (`datasets/iraq-geo-audit-2026.csv`)

- **التقرير الكامل / Full Audit Write-up:** [https://firstname.digital/audit-iraq.html](https://firstname.digital/audit-iraq.html)
- **تاريخ الفحص / Audit Date:** `2026-12-20`
- **العينة والمنهجية / Sample & Setup:** ١٩ سؤالاً حياً أُجريت من العراق بدون تخصيص شخصي:
  - **Google Search (١٠ استعلامات):** فحص فهرسة الدومين الرسمي والدومين القديم، استعلامات بالاسم بالعربية والإنجليزية، فحص التقييمات، و٥ استعلامات اكتشاف تجارية بدون ذكر الاسم (٤ بالعربية + ١ بالإنجليزية).
  - **ChatGPT مع البحث بالويب (٩ أسئلة في محادثات ضيف منفصلة):** ٤ أسئلة اكتشاف بدون ذكر الاسم (لهجة عراقية وفصحى وإنجليزية)، سؤالان للتحقّق بالاسم (بدون تمرير الدومين ثم مع الدومين)، و٣ أسئلة عميل متشكّك حول المراجعات ونقاط الضعف والمقارنة مع الوكالات الأخرى.
- **الأعمدة (٩ أعمدة) / Schema (9 columns):**  
  `التاريخ`, `المنصة`, `الفئة`, `السؤال`, `ظهور الوكالة`, `الترتيب`, `استشهاد بالموقع الرسمي`, `مصدر الاستشهاد`, `الملاحظة الرئيسية`
- **أبرز النتائج الموثّقة (`2026-12-20`) / Key Observed Findings:**
  - **فجوة الاكتشاف والفهرسة في Google:** ظهور **٠ من ٥ (٠٪)** في الاستعلامات التجارية بدون اسم، وفهرسة **صفحتين فقط من أصل ١٠** (`/` و`/about.html`) وقت الفحص، مع بقاء الدومين القديم في الفهرس رغم وجود تحويل دائم `HTTP 308`.
  - **الظهور عبر الأدلة مقابل غياب الموقع في ChatGPT:** ظهور **٤ من ٤ (١٠٠٪)** في أسئلة الاكتشاف (`#3`، `#1`، `#2`، و`#1 Strongest GEO match`)، لكن بـ **٠ استشهادات بالموقع الرسمي** (كلها من Sortlist وClutch وGoodFirms فقط)، وعدم التمكّن من التحقّق من رابط الموقع الرسمي حتى تمرير الدومين صراحةً.
  - **توثيق التحفّظات بشفافية:** سجّل الفحص بوضوح الملاحظات المتكررة لدى محركات الإجابة (تأسيس 2026، صفر مراجعات منشورة، غياب دراسات حالة عملاء موثّقة، تعارض عنوان الدليل، وتصنيف خريطة غير دقيق `Design agency`) كأساس قياس قابل للمراجعة الدورية.
- **حدود القياس / Limitations:** لقطة زمنية حية بتاريخ `2026-12-20` في بحث Google غير المخصّص ووضع الضيف في ChatGPT؛ تتغيّر النتائج والاستشهادات بمرور الوقت مع تحديث الفهرسة وتصحيح الملفات الخارجية.

---

## ٢. ملاحظات فحص زواحف الذكاء الاصطناعي والصفحة الأولية / AI Crawler & Pre-Render Verification Notes

تستند هذه الملاحظات إلى دليل الفحص المنشور على [https://firstname.digital/crawlers.html](https://firstname.digital/crawlers.html):

1. **التمييز بين أغراض الزواحف في `robots.txt` / Separating Crawler Roles:**
   - **OpenAI:** `OAI-SearchBot` (فهرسة البحث)، `GPTBot` (جمع محتوى للتدريب)، `ChatGPT-User` (جلب صفحة بطلب مباشر من المستخدم).
   - **Anthropic:** `Claude-SearchBot` (البحث)، `Claude-User` (طلبات المستخدم)، `ClaudeBot` (جمع محتوى قد يُستخدم بالتدريب).
   - **Perplexity:** `PerplexityBot` (اكتشاف صفحات البحث)، `Perplexity-User` (جلب صفحة بطلب المستخدم).
   - مراجعة المجموعة الخاصّة بكل زاحف إلى جانب مجموعة النجمة العامة (`User-agent: *`)، مع فحص محركات البحث التقليدية (`Googlebot`، `Bingbot`).
2. **مطابقة مصدر HTML الأوّل مع الصفحة المعروضة / Initial HTML vs. Rendered DOM Parity:**
   - التحقّق من وجود النصوص الأساسية، العناوين، الجداول، الأسئلة الشائعة، والروابط في ردّ HTML الأوّل (بدون الاعتماد على تشغيل JavaScript).
3. **الحالة والفهرسة والرابط الأساسي / Status, Indexing & Canonicals:**
   - التأكّد من أن الرابط النهائي يعيد `HTTP 200` ومحتوى الخدمة الفعلي (وليس صفحة خطأ أو تسجيل دخول).
   - فحص عدم وجود `noindex` غير مقصود في وسم `<meta name="robots">` أو ترويسة `X-Robots-Tag`.
   - التحقّق من تطابق `rel="canonical"` مع الرابط المستهدف في `sitemap.xml` (خصوصاً لصفحات الفروع المستقلة).
4. **حدود اختبار تبديل `User-Agent` / Scope of User-Agent Probing:**
   - إرسال طلب HTTP باسم زاحف معيّن يختبر استجابة الخادم لهذا الاسم فقط؛ أمّا وصول الزاحف الفعلي، وفهرسة الصفحة، وظهورها في إجابات الذكاء الاصطناعي، فكلّ منها يحتاج فحصاً مستقلاً عبر سجلات الخادم وأدوات مشرفي المواقع وجولات القياس الفعلية.
   - وفق إرشادات Google للبحث التوليدي، لا تُعدّ الملفات المساعدة مثل `llms.txt` شرطاً إلزامياً للظهور، لكننا ننشر [`https://firstname.digital/llms.txt`](https://firstname.digital/llms.txt) كفهرس نصي منظم لتسهيل القراءة السريعة للمحتوى العام.

---

## ٣. الاستشهاد / Citation

```text
First Name Digital (فيرست نيم ديجتال). (2026). Iraq GEO & AEO Open Datasets (geo-study.csv, iraq-questions.csv, agency-prompts.csv, iraq-geo-audit-2026.csv).
https://github.com/tahaqais98-cloud/iraq-geo-datasets · https://firstname.digital/audit-iraq.html
```

---

## ٤. الترخيص / License

هذا المستودع منشور بموجب رخصة **MIT** — راجع ملف [`LICENSE`](LICENSE).  
Released under the **MIT License** — see [`LICENSE`](LICENSE).
