# مختبر محرك التوصية | Recommendation Engine Lab

**المبرمج مرتضى / Programmer Mortada**

🔗 **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/recommendation-engine-lab/

## الوصف (عربي)

نفس تقنية أنظمة التوصية في Netflix وAmazon — بيدك وبالعربي، وتعمل بالكامل في متصفحك على بيانات تقييمات حقيقية تدخلها أنت. أربعة نماذج حقيقية تُدرَّب وتُقارن بصدق على بيانات اختبار محجوزة:

1. **خط الأساس** — متوسط عام + انحياز مستخدم + انحياز عنصر (شعبية مرجّحة).
2. **ترشيح تعاوني عنصر-عنصر (Item-CF)** — تشابه cosine معدّل بين العناصر من المقيّمين المشتركين، مع تقليص (shrinkage) عند قلة المشتركين.
3. **ترشيح تعاوني مستخدم-مستخدم (User-CF)** — جيران ذوق بتشابه Pearson حقيقي (كل مستخدم ممركز بمتوسطه هو).
4. **تحليل مصفوفات Matrix Factorization** — عوامل كامنة وانحيازات تُتعلَّم بتدرّج SGD حقيقي (K وepochs ومعدل التعلم والتنظيم قابلة للضبط، ومنحنى RMSE لكل epoch مرسوم).

لوحة تحكم بارزة بمؤشرات محسوبة من بياناتك الفعلية: المستخدمون/العناصر/التقييمات، تفرّق المصفوفة، متوسط التقييم، أفضل نموذج وRMSE وPrecision@5 وتغطية الكتالوج بين مستخدمي التقييم (وتظهر «—» إن لم يوجد مستخدمو تقييم)، مع رسوم متحركة وسجل أحداث. التقييم كامل: RMSE وMAE وPrecision@5 وRecall@5 وNDCG@5 على اختبار محجوز بتقسيم حتمي ببذرة، وترتيب تلقائي للنماذج مع اختيار يدوي. كل توصية تحمل درجتها المتوقعة وتفسيرها الحقيقي (عناصر مشابهة قيّمتها / جيران ذوقك / مساهمة العوامل الكامنة). استكشاف تشابه العناصر (تشابه مُقلَّص shrinkage موسوم، لا cosine خام)، مصفوفة تفرّق مرئية، توزيع التقييمات، تصدير توصيات CSV (مع عمود مصدر البيانات) وتقرير JSON ونسخ ملخص، ومعالجة صريحة للبداية الباردة (cold start — نموذج popularity). تقييماتك تبقى في متصفحك (localStorage)؛ أسئلة صابونة العامة فقط تُرسل إلى خادم صابونة للإجابة، وأسئلة المشروع وبياناتك تُجاب محلياً. مساعد «صابونة AI» داخل المشروع يشرح ويجيب من بياناتك الحية.

> ملاحظة: عند أول فتح تُحمَّل **عينة للتجربة** موسومة بوضوح (24 مستخدماً × 18 فيلماً) لتجربة فورية — استبدلها ببياناتك الحقيقية من قسم البيانات. إن أضفت بياناتك فوق العينة تصبح البيانات **مخلوطة** وتُوسم صراحة في الشارة والملاحظة والملخص وJSON حتى تستبدل الكل.

## طريقة الاستخدام خطوة بخطوة (عربي)

1. افتح رابط المعاينة أعلاه — ستظهر لوحة التحكم فوراً بمؤشرات العينة الموسومة.
2. **استبدل العينة ببياناتك:** في قسم «بيانات التقييمات» الصق CSV بصيغة `user,item,rating` (تقييم 1–5؛ فواصل `,` أو `;` أو Tab؛ العناوين اختيارية) أو ارفع ملف `.csv` (الرفع يستبدل، مع تأكيد)، ثم «استيراد (استبدال)» أو «إضافة للبيانات». الصفوف الفاسدة (بما فيها الأعمدة الزائدة) تُبلَّغ بسطرها وسببها ولا تُبتلع بصمت، والبيانات الضخمة جداً (>15000 تقييم) تُحذَّر قبل الاستيراد لأن التدريب في المتصفح قد يبطئ. أو أضف تقييماً يدوياً: مستخدم + عنصر + نجوم.
3. **درّب وقارن:** في قسم النماذج اضبط عوامل MF ‏(K) وجولات التدريب (Epochs) ومعدل التعلم والتنظيم ونسبة الاختبار والبذرة إن شئت، ثم «درّب وقيّم الآن». الجدول يرتّب النماذج بـRMSE على الاختبار المحجوز؛ الأفضل يُختار تلقائياً ويمكنك اختيار غيره يدوياً بزر «استخدمه».
4. **احصل على توصيات:** اختر مستخدماً وعدد Top-N ثم «ولّد التوصيات» — كل توصية بدرجة متوقعة وسبب حقيقي. جرّب اسماً جديداً لترى تنبيه البداية الباردة وتوصيات الشعبية.
5. **استكشف:** أشبه العناصر لأي عنصر بتشابه cosine مُقلَّص (shrinkage) موسوم مع الخام وعدد المشتركين، والسالبة منفصلة، مصفوفة التفرّق المرئية، والأكثر شعبية بمتوسط بايزي.
6. **صدّر:** توصيات CSV، تقرير تقييم JSON، بياناتك CSV، أو انسخ ملخصاً نصياً.
7. بدّل اللغة عربي/English من الزر أعلى الصفحة، واسأل صابونة AI (الكرة الحمراء) عن أفضل نموذج أو أرقام بياناتك.

## Description (English)

The same recommendation technology behind Netflix and Amazon — in your hands, running entirely in your browser on real ratings data you provide. Four real models are trained and honestly compared on held-out test data:

1. **Baseline** — global mean + user bias + item bias (weighted popularity).
2. **Item–Item Collaborative Filtering** — adjusted cosine similarity between items from co-raters, with shrinkage when co-raters are few.
3. **User–User Collaborative Filtering** — taste neighbours via true Pearson similarity (each user centred by their own mean).
4. **Matrix Factorization** — latent factors and biases learned by real SGD (tunable K, epochs, learning rate and regularization, with a plotted per-epoch RMSE curve).

A prominent dashboard shows indicators computed from your actual data: users/items/ratings, matrix sparsity, mean rating, best model with RMSE, Precision@5 and catalog coverage among evaluated users (shown as — when there are none), plus animated charts and an event log. Full evaluation: RMSE, MAE, Precision@5, Recall@5 and NDCG@5 on a deterministic seeded train/test split, automatic model ranking with manual override. Every recommendation carries its predicted score and a real explanation (similar items you rated / taste neighbours / latent-factor contributions). Item-similarity explorer (labelled shrinkage-adjusted similarity, not raw cosine), visual sparsity matrix, rating distribution, CSV export (with a data-source column)/JSON export, copyable summary, and explicit cold-start handling (popularity model). Your ratings stay in your browser (localStorage); only general Sabouna questions are sent to the Sabouna server, while project and your-data questions are answered locally. The in-project **Sabouna AI** assistant explains the lab and answers from your live data.

> Note: on first open a clearly labelled **trial sample** loads (24 users × 18 films) for instant exploration — replace it with your real data in the Data section. Adding your data on top of the sample makes it **mixed**, explicitly labelled in the badge, note, summary and JSON until you replace everything.

## How to use, step by step (English)

1. Open the live preview link above — the dashboard appears immediately with the labelled sample's indicators.
2. **Replace the sample with your data:** in the Ratings Data section, paste CSV as `user,item,rating` (rating 1–5; comma, semicolon or tab delimiters; optional header) or upload a `.csv` file (upload replaces, with confirmation), then Import (replace) or Append. Bad rows (including extra columns) are reported with line and reason, never silently swallowed, and very large datasets (>15,000 ratings) warn before import because in-browser training may slow down. Or add a rating manually: user + item + stars.
3. **Train and compare:** in the Models section, tune MF factors (K), epochs, learning rate, regularization, test ratio and seed if you like, then Train & evaluate. The table ranks models by held-out RMSE; the best is auto-selected and you can override with “Use”.
4. **Get recommendations:** pick a user and Top-N count, then Generate — each pick has a predicted score and a real reason. Try a brand-new name to see the cold-start notice and popularity picks.
5. **Explore:** most-similar items with labelled shrinkage-adjusted cosine scores (raw shown too, negatives separated), the visual sparsity matrix, and Bayesian-average popularity.
6. **Export:** recommendations CSV, evaluation report JSON, your ratings CSV, or copy a text summary.
7. Switch Arabic/English from the top button, and ask Sabouna AI (the red ball) about the best model or your data's numbers.

---

**الاعتماد / Credit:** المبرمج مرتضى / Programmer Mortada — مشروع من برنامج المشاريع اليومية (هندسة ذكاء اصطناعي).
