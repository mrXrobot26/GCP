<div dir="rtl" lang="ar">

# الـ Cloud Storage: الـ Buckets والـ Storage Classes والـ Lifecycle Management، الحلقة (EP-08)

**عربي** | [English](README.md)

في EP-07 اتكلمنا عن الـ disks. الـ disk هو المكان الصح للـ operating system أو للـ database، بس مش مكان كويس لمليون صورة منتج. هتضطر تسيب VM شغالة بس عشان تعرض الصور، وتخمّن محتاج مساحة قد إيه، وتكبّر الـ disk كل ما المساحة تخلص.

الملفات اللي زي الصور والفيديوهات والتقارير والـ logs والـ backups مكانها الـ **Cloud Storage**، وده الـ object storage بتاع Google Cloud. قابلناه على السريع في EP-01 وعملنا bucket في EP-05. والجزء ده بيشرحه على مهله: يعني إيه buckets و objects، والداتا بتاعتك بتتحفظ فين، وبتدفع على إيه، والأربع storage classes، وإزاي تنقل الداتا القديمة لـ classes أرخص لوحدها، ومين يقدر يوصل لملفاتك.

## الـ Block storage والـ object storage

الـ disk هو **block storage**. الـ VM بتشوفه كأنه drive خام، وبتحط عليه file system، وتقدر تغيّر كام byte في نص ملف آلاف المرات في الثانية. وده اللي الـ operating systems والـ databases محتاجينه.

أما الـ Cloud Storage فهو **object storage**. مفيش drive ومفيش حاجة تعملها mount. بتبعت الملف كله على بعضه عن طريق HTTPS، وبيتحفظ تحت اسم. وبعدين أي حد معاه permission يطلب الاسم ده، وياخد الملف.

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">المقارنة</th><th align="right" style="text-align:right">الـ disk (يعني block storage)</th><th align="right" style="text-align:right">الـ Cloud Storage (يعني object storage)</th></tr>
</thead>
<tbody>
<tr><td>ينفع لإيه</td><td>الـ operating systems والـ databases</td><td>الصور والفيديوهات والـ backups والـ logs والتقارير، وأي نوع ملفات</td></tr>
<tr><td>بتوصله إزاي</td><td>من خلال VM متركب عليها</td><td>عن طريق HTTPS، من أي مكان، ومن غير VM</td></tr>
<tr><td>تغيير ملف</td><td>أي حتة منه، وهو في مكانه</td><td>بترفع الملف كله من جديد</td></tr>
<tr><td>الحجم</td><td>انت اللي بتختاره، وبتدفع عليه كله</td><td>مفيش حد أقصى، وبتدفع على اللي مخزّنه بس</td></tr>
<tr><td>عايش فين</td><td>في zone واحدة، أو اتنين</td><td>في region واحدة، أو كذا region</td></tr>
</tbody>
</table>

أغلب التطبيقات بتستخدم الاتنين. الـ database قاعدة على disk، وشايلة اسم المنتج وسعره ومسار الصورة بتاعته. والصورة نفسها قاعدة في Cloud Storage.

## الـ Objects والـ buckets

كل ملف بتخزّنه اسمه **object**. والـ object من جزئين: الـ **data**، يعني الملف نفسه، والـ **metadata**، ودي شوية معلومات عن الملف، زي اسمه وحجمه ونوعه والـ storage class بتاعه.

والـ objects عايشة جوه **buckets**. والـ bucket هو وعاء (container) بتعمله جوه project.

![فيه project اسمه my-shop، وفيه buckets اتنين: الأول my-shop-images، وجواه logo.png و products/42.jpg و products/43.jpg، والتاني my-shop-backups، وجواه اتنين database dumps وملف orders.csv. وعنوان object واحد هو gs://my-shop-images/products/42.jpg: اسم الـ bucket، يعني my-shop-images، مش متكرر على Google Cloud كلها، واسم الـ object أو الـ key، يعني products/42.jpg، مش متكرر جوه الـ bucket بتاعه. والـ object متكوّن من data، يعني الملف نفسه، لحد 5 TiB وبأي صيغة، و metadata: يعني اسمه وحجمه ونوعه والـ storage class وتاريخ إنشائه. ومفيش folders حقيقية هنا: الـ products/ هي بس أول جزء من اسم الـ object.](images/buckets-and-objects.drawio.svg)

عن الـ buckets:

- **الاسم مش بيتكرر على Google Cloud كلها**، مش بس في الـ project بتاعك. لو أي حد في العالم عنده bucket اسمه `photos`، مش هتعرف تستخدم الاسم ده. والأسامي بتبقى حروف صغيرة وأرقام وشرطات (dashes) و underscores ونقط، من 3 لـ 63 حرف.
- أسامي الـ buckets مش سر. أي حد يقدر يعرف إذا كان الاسم متاخد ولا لأ، فمتحطش فيه معلومات خاصة.
- مينفعش تغيّر اسم bucket. بتعمل واحد جديد وتنقل الـ objects عليه.
- مفيش حد أقصى للي الـ bucket يشيله، ولا لعدد الـ buckets اللي عندك. والـ bucket الفاضي مش بيكلف حاجة.
- مينفعش تحط bucket جوه bucket تاني.

وعن الـ objects:

- **الاسم**، واسمه كمان الـ key، مش بيتكرر جوه الـ bucket بتاعه. ولو رفعت ملف باسم موجود بالفعل، الـ object الجديد بياخد مكان القديم.
- الـ object الواحد ممكن يوصل لحد 5 TiB.
- الـ objects مينفعش تتعدل وهي في مكانها. عشان تغيّر ملف، بترفع النسخة الجديدة بنفس الاسم.
- **مفيش folders حقيقية.** في `products/42.jpg`، الـ slash مجرد حرف في الاسم. والـ console بتعرض `products` كأنه folder عشان التصفح يبقى أسهل. ولو محتاج folders حقيقية، مثلًا عشان شغل big data، تقدر تشغّل الـ *hierarchical namespace* وانت بتعمل الـ bucket.

## الداتا بتاعتك بتتحفظ فين

وانت بتعمل الـ bucket، بتختار الـ location بتاعه، وفيه تلات أنواع:

- الـ **Region.** الداتا بتاعتك بتقعد في region واحدة، زي `europe-west3`، ومتنسخة على الأقل في zones اتنين منها. لو zone وقعت، الـ bucket بيفضل شغال. ولو الـ region كلها وقعت، مش هتعرف توصل للداتا لحد ما ترجع.
- الـ **Dual-region.** الداتا بتتحفظ في regions اتنين، وانت عارف بالظبط هما مين. فيه أزواج جاهزة، زي `eur4`، وده هولندا وفنلندا، وتقدر كمان تختار زوج بنفسك في نفس القارة. ولو واحدة من الـ regions وقعت، الـ bucket بيكمّل من التانية، ومش محتاج تعمل أي حاجة.
- الـ **Multi-region.** بتختار منطقة كبيرة، يا `EU` يا `US` يا `ASIA`، و Google بتحفظ الداتا بتاعتك على الأقل في regions اتنين جواها. وانت مش بتختار هما مين. وده برضه بيستحمل إن region كاملة تقع.

![تلات أنواع للـ location بتاع الـ bucket. الأول الـ region، مثلًا europe-west3: نسخ على الأقل في zones اتنين من region واحدة، وبيفضل شغال لو zone وقعت، وحوالي 23 دولار لكل 1 TB من الـ Standard في الشهر، وينفع لما الـ VMs والداتا يبقوا في نفس الـ region، لأنه سريع ومفيش تكلفة network بينهم. والتاني الـ dual-region، مثلًا eur4: فيه regions اتنين، هولندا وفنلندا، وانت اللي بتختارهم، وبيفضل شغال لو region كاملة وقعت، وحوالي 44 دولار، وينفع للداتا المهمة جدًا لما يبقى عندك VMs في الاتنين، وللـ disaster recovery. والتالت الـ multi-region، يا EU يا US يا ASIA: فيه regions اتنين أو أكتر، و Google هي اللي بتختارهم، وبيفضل شغال لو region كاملة وقعت، وحوالي 26 دولار، وينفع للمحتوى اللي المستخدمين بتوعه متوزعين على قارة أو على العالم. وفي الـ dual-region والـ multi-region، النسخ للـ region التانية بيكلف 0.02 دولار لكل GB.](images/bucket-locations.drawio.svg)

ممكن تتوقع إن الـ multi-region هو الأغلى والأعلى في الـ availability، عشان اسمه الأكبر. بس هو لا ده ولا ده. الـ dual-region والـ multi-region ليهم نفس الـ availability، والـ dual-region هو الأغلى، لأنك بتدفع تمن storage كامل في regions اتنين انت اللي اخترتهم.

والنسخة اللي بتروح للـ region التانية مش بتتعمل في لحظتها. الرفع بينجح أول ما الداتا تبقى في أمان في region واحدة، وبعدها النسخة بتحصل، غالبًا في خلال دقايق، وتقريبًا دايمًا في خلال ساعة. ولو ده بطيء عليك، الـ dual-regions فيها اختيار اسمه **turbo replication**، بيخلّص النسخة في خلال 15 دقيقة، بسعر أعلى.

عشان تختار، اسأل نفسك:

1. **الـ VMs والمستخدمين فين؟** لو الـ VMs بتاعتك هي اللي بتقرا أغلب الوقت، حط الـ bucket في نفس الـ region بتاعتها. ده الأسرع، والـ traffic بينهم ببلاش.
2. **الداتا دي مهمة قد إيه؟** لو region وقعت، التطبيق يقدر يستنى كام ساعة؟ لو ميقدرش، روح لـ dual-region أو multi-region.
3. **محتاج سرعة قد إيه؟** في الـ multi-region، انت مش عارف الداتا جاية من أنهي region، فالسرعة ممكن تختلف.
4. **تقدر تدفع كام؟** الـ region الواحدة هي الأرخص.

واختار بعناية، لأن الـ location مش setting تقدر تغيّره بعدين بضغطة. غالبًا هتعمل bucket جديد وتنقل كل حاجة عليه.

## بتدفع على إيه

![التطبيق بتاعك بيرفع على bucket، والمستخدمين على الإنترنت بينزّلوا منه. وفيه أربع تكاليف، مترقّمة. رقم 1، الـ Storage: كل GB بتحتفظ بيه، طول ما انت محتفظ بيه، وبيعتمد على الـ storage class والـ location بتاع الـ bucket. رقم 2، الـ Operations: كل request، زي الرفع والنسخ والـ list والقراءة، نص سنت لكل 1,000 عملية رفع في الـ Standard، وأكتر في الـ classes الأبرد، والمسح ببلاش. رقم 3، الـ Data retrieval: كل GB بتقراه من الـ classes الأبرد، ببلاش في الـ Standard، وبعدين لحد 0.05 دولار لكل GB في الـ Archive. رقم 4، الـ Network: كل GB بيخرج من Google Cloud، حوالي 0.12 دولار لكل GB لأغلب الإنترنت، وببلاش لـ VM في نفس الـ region بتاعة الـ bucket. والرفع بتدفع عليه operations بس، ودخول الداتا نفسه ببلاش. والتنزيل بتدفع عليه operations و retrieval و network. والـ buckets اللي dual-region و multi-region بتزوّد واحدة كمان: نسخ كل GB بتكتبه للـ region التانية.](images/what-you-pay.drawio.svg)

فيه أربع حاجات في الفاتورة:

1. الـ **Storage**: كل GB بتحتفظ بيه، طول ما انت محتفظ بيه.
2. الـ **Operations**: كل request، زي الرفع أو النسخ أو الـ list أو القراءة. دي مبالغ صغيرة جدًا، ومش بتفرق غير مع ملايين الـ requests. والمسح ببلاش.
3. الـ **Data retrieval**: كل GB بتقراه من واحد من الـ storage classes الأبرد. والقراءة من الـ Standard ببلاش.
4. الـ **Network**: كل GB بيخرج من Google Cloud، مثلًا لما حد ينزّل ملف عن طريق الإنترنت. والرفع ببلاش، وكمان القراءة من VM في نفس الـ region بتاعة الـ bucket.

والرابعة دي بتفاجئ ناس كتير. إنك تخزّن 1 TB لمدة شهر بيكلف حوالي 23 دولار، بس لو المستخدمين نزّلوا الـ 1 TB ده مرة واحدة عن طريق الإنترنت، فده حوالي 120 دولار. وده سبب كمان إنك تحط CDN قدام الملفات المشهورة (زي ما قلنا في EP-01).

وفيه واحدة سهل تفوتك: **الـ objects اللي مسحتها بتفضل تكلفك لفترة**. الـ Cloud Storage بيحتفظ by default بالـ objects الممسوحة 7 أيام، عشان تقدر ترجّعها لو مسحت حاجة بالغلط. ده اسمه **soft delete**، وبتدفع على تخزين الـ objects دي لحد ما الـ 7 أيام يخلصوا. ولو عندك bucket فيه ملفات مؤقتة بس، تقدر تقفل الـ soft delete عليه.

## الـ Storage classes

مش كل الداتا بتتستخدم بنفس الطريقة. خد عندك online shop:

- **داتا شغالة**: صور المنتجات والفيديوهات وملفات الـ config. الناس بتفتحها طول اليوم.
- **داتا بتبص عليها من وقت للتاني**: تقارير المبيعات، والـ logs بتاعة اللي المستخدمين عملوه، والـ backups القريبة. يمكن حد يفتحها مرة في الشهر.
- **داتا في الأرشيف**: صور حملة إعلانية خلصت، وعقود قديمة، وسجلات القانون بيلزمك تحتفظ بيها. محدش بيفتحها، بس مينفعش تمسحها.

تدفع نفس السعر على التلاتة ليه؟ مش لازم. كل object ليه **storage class**، وفيه أربعة:

![أربع storage classes، بأسعار تقريبية لـ bucket في europe-west3. الـ Standard، بيتقري كتير: صور المنتجات، وفيديوهات الناس بتتفرج عليها، وملفات الـ config، و 23 دولار عشان تخزّن 1 TB شهر، والقراءة ببلاش، ومفيش حد أدنى للتخزين. الـ Nearline، بيتقري مرة في الشهر أو أقل: تقارير مبيعات الشهر اللي فات، والـ logs، والـ backups القريبة، و 13 دولار، و 10 دولار عشان تقرا 1 TB، و 30 يوم حد أدنى. الـ Coldline، بيتقري مرة كل تلات شهور أو أقل: الـ logs الأقدم، والـ backups اللي بتتمنى متحتاجهاش، و 6 دولار، و 20 دولار عشان تقرا 1 TB، و 90 يوم حد أدنى. الـ Archive، بيتقري أقل من مرة في السنة: عقود قديمة، وسجلات لازم تحتفظ بيها بالقانون، و 2.50 دولار، و 50 دولار عشان تقرا 1 TB، و 365 يوم حد أدنى. كل ما تقرّب من الـ Standard، التخزين أغلى والقراءة أرخص. وكل ما تقرّب من الـ Archive، التخزين أرخص والقراءة أغلى. وكل الـ classes بتفتح الملف في milliseconds، والـ Archive منهم.](images/storage-classes.drawio.svg)

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">الـ class</th><th align="right" style="text-align:right">للداتا اللي بتقراها</th><th align="right" style="text-align:right">تخزين 1 TB شهر</th><th align="right" style="text-align:right">قراءة 1 TB</th><th align="right" style="text-align:right">الحد الأدنى للتخزين</th></tr>
</thead>
<tbody>
<tr><td>الـ Standard</td><td>كتير</td><td>حوالي 23 دولار</td><td>ببلاش</td><td>مفيش</td></tr>
<tr><td>الـ Nearline</td><td>مرة في الشهر أو أقل</td><td>حوالي 13 دولار</td><td>حوالي 10 دولار</td><td>30 يوم</td></tr>
<tr><td>الـ Coldline</td><td>مرة كل تلات شهور أو أقل</td><td>حوالي 6 دولار</td><td>حوالي 20 دولار</td><td>90 يوم</td></tr>
<tr><td>الـ Archive</td><td>أقل من مرة في السنة</td><td>حوالي 2.50 دولار</td><td>حوالي 50 دولار</td><td>365 يوم</td></tr>
</tbody>
</table>

الأسعار دي لـ `europe-west3`. وبتختلف شوية من location للتاني وبتتغير مع الوقت، فبص على [صفحة الأسعار](https://cloud.google.com/storage/pricing) قبل ما تبني حساباتك عليها. و"القراءة" هنا معناها تكلفة الـ retrieval بس. لو الداتا خرجت من Google Cloud، تكلفة الـ network بتيجي فوقيها.

يعني هي مقايضة: **كل ما التخزين يرخص، القراءة تغلى**. بص على الـ Nearline. بيوفرلك 10 دولار على كل TB كل شهر، وقراءة الـ TB ده مرة واحدة بتكلف 10 دولار. لو قريت كل حاجة مرة في الشهر، ماوفرتش حاجة. ولو قريتها أقل من كده، انت كسبان. ومن هنا جت "مرة في الشهر" اللي في الجدول.

أما اللي *مش* بيتغير بين الـ classes: كلهم بيدوك الملف في milliseconds. الـ Archive في Cloud Storage مش شريط (tape) هتستناه ساعات. والـ durability كمان واحدة، 99.999999999% في السنة (يعني حداشر تسعة). الـ availability بس هي اللي أقل شوية في التلات classes الأبرد.

### الحد الأدنى لمدة التخزين

الـ Nearline والـ Coldline والـ Archive ليهم حد أدنى لمدة التخزين. تقدر تمسح الـ object قبلها، بس هتدفع كأنه قعد لحد آخرها.

ارفع ملف على الـ Archive وامسحه تاني يوم، وهتدفع على 365 يوم. اعمل نفس الحاجة في الـ Standard، وهتدفع على يوم واحد. فمتحطش ملفات عمرها قصير في class بارد، مهما كان شكله رخيص.

### اختيار الـ class

الـ class تبع الـ **object**، مش تبع الـ bucket، فالـ bucket الواحد ممكن يبقى فيه objects من الأربع classes. اللي الـ bucket عنده هو **default class**، وده بيتستخدم مع أي رفع مطلبش حاجة تانية. وهو Standard إلا لو غيّرته، ولو غيّرته بعدين بيأثر على الـ objects الجديدة بس.

تقدر ترفع على class معين على طول:

<div dir="ltr">

```bash
gcloud storage cp backup.tar gs://BUCKET_NAME --storage-class=COLDLINE
```

</div>

أو تغيّر الـ class بتاع object موجود بالفعل:

<div dir="ltr">

```bash
gcloud storage objects update gs://BUCKET_NAME/backup.tar --storage-class=ARCHIVE
```

</div>

خلي بالك من الأمر التاني ده. هو بيكتب الـ object من جديد، وبالنسبة للفاتورة، الكتابة من جديد معناها قراءة ومسح: بتدفع تكلفة الـ retrieval، ولو الـ object ماكمّلش الحد الأدنى في الـ class القديم، بتدفع على الباقي منه.

(وفيه كمان class خامس اسمه Rapid، لشغل الـ AI والـ analytics اللي محتاج سرعة عالية جدًا. وبيشتغل بس في نوع خاص من الـ buckets عايش في zone واحدة، فتقدر تتجاهله دلوقتي.)

## نقل الداتا القديمة أوتوماتيك

أغلب الداتا بتبدأ سخنة وبعدين تبرد. فيديو منتج جديد الناس بتتفرج عليه طول الأسبوع. بعد شهر، قليل اللي بيفتحه، وبعد سنة محدش بيفتحه. هو بدأ في الـ class الصح، بس مابقاش في الـ class الصح، وانت مش هتعدّي على ملفاتك كل شهر وتنقلها بإيدك.

فيه طريقتين تخلي الـ Cloud Storage يعمل ده: الـ lifecycle rules، وفيها انت اللي بتقرر الـ objects تتنقل إمتى، والـ Autoclass، وفيه Google هي اللي بتقرر.

### الـ Lifecycle rules

الـ **Object Lifecycle Management** هو مجموعة rules بتحطها على bucket. وكل rule فيها **action** وشرط (condition) أو أكتر. ولما object يحقق كل الشروط بتاعة rule، الـ Cloud Storage بيعمل الـ action مكانك.

![حياة object تحت أربع lifecycle rules. بيترفع على الـ Standard في يوم 0، وبيتنقل للـ Nearline في يوم 30، وللـ Coldline في يوم 90، وللـ Archive في يوم 365، وبيتمسح في يوم 730. والـ rules اللي على الـ bucket: لما الـ age يبقى 30، الـ action هو SetStorageClass لـ NEARLINE، ولما يبقى 90، لـ COLDLINE، ولما يبقى 365، لـ ARCHIVE، ولما يبقى 730، الـ action هو Delete. وحاجات كويس تعرفها: الـ age بيتحسب من يوم الرفع، مش من آخر قراءة، والـ rules بتمشي كمان على الـ objects اللي موجودة بالفعل في الـ bucket، والـ rules بتنقل الـ objects لـ class أبرد بس، وعمرها ما بترجّعها لـ class أسخن، والـ rule الجديدة أو اللي اتغيرت ممكن تاخد لحد 24 ساعة، وكل نقلة بتكلف operation واحدة لكل object. وانت اللي بتختار الخطوات والأيام، وعادي تروح من الـ Standard للـ Archive على طول، أو للـ Delete.](images/lifecycle.drawio.svg)

الـ rules اللي في الصورة شكلها كده في ملف:

<div dir="ltr">

```json
{
  "rule": [
    {
      "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
      "condition": {"age": 30}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
      "condition": {"age": 90}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "ARCHIVE"},
      "condition": {"age": 365}
    },
    {
      "action": {"type": "Delete"},
      "condition": {"age": 730}
    }
  ]
}
```

</div>

وبتحطها على الـ bucket بالأمر ده:

<div dir="ltr">

```bash
gcloud storage buckets update gs://BUCKET_NAME --lifecycle-file=lifecycle.json
```

</div>

وتقدر كمان تعمل نفس الـ rules من الـ console، في تاب **Lifecycle** بتاع الـ bucket.

مش لازم الأربع خطوات كلهم. الملفات المؤقتة ممكن يبقى ليها rule واحدة بتمسحها بعد 7 أيام. والـ logs ممكن تروح من الـ Standard للـ Archive على طول. وغير الـ age، الـ rule تقدر تبص على أول اسم الـ object أو آخره (زي <code dir="ltr">logs/</code> أو <code dir="ltr">.tmp</code>)، وعلى حجمه، والـ class اللي هو فيه دلوقتي، وتاريخ إنشائه.

وفيه كام حاجة تعرفها قبل ما تعتمد عليها:

- **الـ age بيتحسب من يوم الرفع**، مش من آخر مرة حد قرا فيها الـ object. الـ rule هتنقل ملف عمره 30 يوم حتى لو ألف واحد فتحه امبارح.
- **الـ rules بتمشي كمان على الـ objects اللي موجودة بالفعل في الـ bucket**، مش على الجديدة بس. لو ضفت rule بتمسح بعد 365 يوم على bucket قديم، أي حاجة أقدم من سنة هتروح. جرّب الـ rules الجديدة على bucket للتجارب الأول.
- **الملف بياخد مكان كل الـ rules اللي على الـ bucket.** لو بتضيف rule، الملف لازم يبقى فيه القديمة كمان.
- **مفيش حاجة بتحصل في ساعتها.** التغيير ممكن ياخد لحد 24 ساعة عشان يتطبق، والـ buckets الكبيرة جدًا بتاخد وقت أطول.
- **الـ rules بتنقل الـ objects لـ classes أبرد بس.** عمرها ما بترجّع واحد للـ Standard.
- **لو فيه rules اتنين انطبقوا في نفس الوقت**، الـ Delete بيكسب النقل، والـ class الأبرد بيكسب الأسخن.

#### الـ Lifecycle rules والحد الأدنى للمدة

لما lifecycle rule هي اللي تنقل الـ object، ده أرخص من إنك تغيّر الـ class بتاعه بنفسك. مفيش تكلفة retrieval ومفيش تكلفة مسح بدري، والوقت اللي قعده بالفعل بيتحسب من الحد الأدنى بتاع الـ class الجديد.

أما المسح فحاجة تانية. لو rule مسحت object من class بارد قبل ما الحد الأدنى يخلص، بتدفع على الباقي. فراجع الـ age اللي في الـ Delete rule بتاعتك. في المثال اللي فوق، الـ objects بتتمسح في يوم 730، يعني بعد الـ 365 يوم اللي الـ Archive بيطلبها بكتير، فمفيش حاجة زيادة تدفعها.

وكل نقلة كمان بتتحسب operation واحدة لكل object، بسعر الـ class الجديد. في الملفات الكبيرة عمرك ما هتاخد بالك منها. أما في الصغيرة جدًا فبتتجمع: نقل مليون ملف كل واحد 10 KB للـ Archive بيكلف حوالي 50 دولار، وكلهم مع بعض بيكلفوا حوالي 0.23 دولار في الشهر في الـ Standard. وعشان تسيب الملفات الصغيرة برّه، ضيف الشرط `sizeAboveBytes` للـ rule.

### الـ Autoclass

الـ lifecycle rules بتشتغل كويس لما تقدر تتوقع الداتا بتاعتك هتتستخدم إزاي. وساعات متقدرش. في موقع المستخدمين بيرفعوا عليه فيديوهات، فيديو بيتنسي في يوم، وفيديو تاني بيرجع للحياة بعد سنتين.

وعشان كده فيه الـ **Autoclass**. بتشغّله على الـ bucket، و Google بتراقب كل object وتنقله على حسب **آخر مرة اتقرا فيها**:

![الـ Autoclass. كل object بيبدأ في الـ Standard. وبعد 30 يوم من غير ما يتقري، بيتنقل للـ Nearline، وبيقف هناك by default. ولو خليت الـ Archive هو آخر class، بيكمّل للـ Coldline بعد 90 يوم من غير قراءة، وللـ Archive بعد 365. وأول ما حد يقرا الـ object، بيرجع للـ Standard. وتحت، مقارنة. الـ lifecycle rules: انت اللي بتحدد الأيام، على حسب عمر الـ object، وأحسن لما تبقى عارف الداتا بتاعتك بتتستخدم إزاي، زي logs محدش بيفتحها بعد شهر. والـ Autoclass: فيه Google بتراقب كل object وتنقله مكانك، وأحسن لما متبقاش عارف إيه اللي هيتقري وإمتى. والـ objects اللي أصغر من 128 KiB بتفضل دايمًا في الـ Standard.](images/autoclass.drawio.svg)

- كل object بيبدأ في الـ Standard، حتى لو وانت بترفعه طلبت class تاني.
- لو محدش قراه 30 يوم، بيتنقل للـ Nearline. **و by default بيقف هناك.** لو عايز الـ objects تكمّل للـ Coldline بعد 90 يوم وللـ Archive بعد 365، خلي الـ Archive هو آخر class وانت بتشغّل الـ Autoclass.
- لما حد يقرا object، بيرجع للـ Standard على طول، مهما كان الـ class اللي كان فيه.
- الـ objects اللي أصغر من 128 KiB بتفضل دايمًا في الـ Standard.

في الـ bucket اللي عليه Autoclass، مفيش تكلفة retrieval ولا تكلفة مسح بدري. وبدل ده، بتدفع مبلغ صغير على المراقبة: 0.0025 دولار في الشهر لكل 1,000 object. ولو شغّلته على bucket فيه داتا بالفعل، فيه كمان تكلفة مرة واحدة عشان كل حاجة تدخل تحته.

الاتنين جنب بعض:

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">المقارنة</th><th align="right" style="text-align:right">الـ lifecycle rules</th><th align="right" style="text-align:right">الـ Autoclass</th></tr>
</thead>
<tbody>
<tr><td>مين بيقرر</td><td>انت</td><td>شركة Google</td></tr>
<tr><td>على أساس إيه</td><td>عمر الـ object واسمه وحجمه وغيرهم</td><td>آخر مرة اتقرا فيها</td></tr>
<tr><td>بيرجّع للـ Standard</td><td>أبدًا</td><td>أيوه، مع أول قراءة</td></tr>
<tr><td>يقدر يمسح objects</td><td>أيوه</td><td>لأ</td></tr>
<tr><td>أحسن لما</td><td>تبقى عارف الداتا بتاعتك بتتستخدم إزاي</td><td>متقدرش تتوقع ده</td></tr>
</tbody>
</table>

مينفعش تستخدم الاتنين عشان ينقلوا objects في نفس الـ bucket. بس ينفع الـ Autoclass يبقى هو اللي بينقلها، ومعاه lifecycle rule بتمسحها بس لما تقدم.

## مين يقدر يوصل لملفاتك

الـ buckets المتسربة كانت ورا حالات كتير من تسريب الداتا، وغالبًا مكانش فيه هجوم ذكي. حد خلى bucket public بالغلط. فتعالى نعدّي على أدوات التحكم واحدة واحدة.

### الـ Public access prevention

الـ **public access prevention** هو قفل على الـ bucket. طول ما هو شغال، محدش يقدر يفتح الـ bucket للإنترنت، حتى لو owner عمل كده من غير قصد. وأي محاولة تدي role لـ `allUsers` أو `allAuthenticatedUsers` (شفناهم في EP-03) بتترفض، وأي access من النوع ده كان موجود قبل كده بيبطّل يشتغل.

الـ console بتشغّله by default وانت بتعمل الـ bucket. أما الـ `gcloud` فلأ، فضيف <code dir="ltr">--public-access-prevention</code> بنفسك.

وفيه buckets المفروض تبقى public، زي واحد شايل الصور بتاعة موقع مفتوح للناس. وعشان تخلي bucket يبقى public فيه خطوتين، وده مقصود:

1. اقفل الـ public access prevention على الـ bucket ده.
2. ادي `allUsers` الـ role بتاعة Storage Object Viewer عليه.

دلوقتي أي حاجة في الـ bucket ده أي حد يقدر يفتحها، على `https://storage.googleapis.com/BUCKET_NAME/OBJECT_NAME`. ولأن الـ Storage Object Viewer بتخلي الناس كمان تعمل list للـ objects، فهيشوفوا أسامي كل ملفاتك. خلي الملفات الـ public في bucket لوحدها، ومفيش معاها أي حاجة تانية. ولو شركتك عندها قواعد على الـ organization كلها، ممكن تمنع ده خالص.

### الـ Uniform bucket-level access

دلوقتي الـ bucket مقفول عن العالم، وانت اللي بتقرر مين يدخل. والطريقة اللي بيتنصح بيها هي الـ **uniform bucket-level access**: الـ permissions بتيجي من الـ IAM بس، وبتحطها على الـ bucket، وبتمشي على كل object جواه.

ده نفس الـ IAM اللي تعرفه من EP-03: فيه principal، و role، والـ bucket هو الـ resource. ودي الـ roles اللي هتستخدمها أكتر حاجة:

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">الـ role</th><th align="right" style="text-align:right">بتسمح بإيه</th></tr>
</thead>
<tbody>
<tr><td>الـ Storage Object Viewer</td><td>تعمل list للـ objects وتقراها</td></tr>
<tr><td>الـ Storage Object Creator</td><td>ترفع objects جديدة، بس متقراهاش ولا تبدّلها ولا تمسحها</td></tr>
<tr><td>الـ Storage Object User</td><td>تقرا وترفع وتبدّل وتمسح objects</td></tr>
<tr><td>الـ Storage Admin</td><td>كل حاجة، ومنها الـ bucket نفسه والـ permissions بتاعته</td></tr>
</tbody>
</table>

مثلًا، عشان تخلي group يقرا كل حاجة في bucket:

<div dir="ltr">

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
    --member=group:GROUP_EMAIL --role=roles/storage.objectViewer
```

</div>

### الـ Fine-grained access

الاختيار التاني هو الـ **fine-grained access**. هنا الـ IAM لسه شغال على الـ bucket، وفوقيه كل object ممكن يبقى ليه لستة خاصة بيه باللي يقدر يوصله، اسمها **access control list**، أو ACL. والـ ACLs هي النظام القديم، من قبل ما الـ Cloud Storage يستخدم الـ IAM.

شكلها مفيدة: ملف واحد في الـ bucket محتاج permissions مختلفة، فتديله ACL. المشكلة إن بقى عندك نظامين مايعرفوش حاجة عن بعض، **وأي واحد فيهم كفاية عشان حد يدخل**. بتبص على الـ IAM policy بتاعة الـ bucket، وتلاقي فيها الفريق بتاعك بس، وتطمن. وفي نفس الوقت، فيه ACL حد حطها على object واحد السنة اللي فاتت، ومخلية حد من برّه يقراه.

![تلات طرق للتحكم في الـ access. الأولى، الـ public access prevention وهو شغال: الـ allUsers بيخبط في حيطة، ومحدش يقدر يفتح الـ bucket للإنترنت، حتى بالغلط، وأي role أو ACL لـ allUsers بتترفض، واللي كانت موجودة قبل كده بتبطّل تشتغل. التانية، الـ uniform access، وده اللي بيتنصح بيه: الفريق عنده IAM role على الـ bucket، اسمها Storage Object Viewer، وبتدي نفس الـ access على كل object جواه، يعني نظام واحد وإجابة واحدة. التالتة، الـ fine-grained access، الطريقة القديمة: الفريق عنده IAM role على الـ bucket، وفيه object واحد، اسمه b.jpg، عليه كمان ACL بتدي partner الـ READER، يعني نظامين، وأي واحد فيهم ممكن يدخّل ناس، فالـ partner يقدر يقرا b.jpg والـ IAM policy بتاعة الـ bucket مش بتبيّن ده. ولو object واحد محتاج access مختلف، حطه في bucket تاني: الـ buckets مش بتكلف حاجة، وانت بتدفع على اللي جواها.](images/access-control.drawio.svg)

فاستخدم الـ uniform access. ولو فيه ملفات محتاجة permissions مختلفة، حطها في **bucket تاني**. الـ bucket الزيادة مش بيكلف حاجة، لأنك بتدفع على اللي جواه بس. (ومع الـ uniform access، تقدر كمان تعمل *managed folder*، وده جزء من الـ bucket ليه IAM roles خاصة بيه.)

ولو شغّلت الـ uniform access على bucket موجود، الـ ACLs بتبطّل تشتغل، فاتأكد الأول إن محدش معتمد عليها. وعندك 90 يوم ترجع فيهم في كلامك، وبعد كده بيبقى نهائي.

### الـ Signed URLs

الـ IAM بينفع للناس والتطبيقات اللي عندها account. طب وعميل في الـ shop بتاعك عايز ينزّل الفاتورة بتاعته؟ ده معندوش Google account في الـ project بتاعك، وانت مينفعش تخلي الفواتير public.

وده بالظبط شغل الـ **signed URL**: لينك لـ object واحد، ولـ action واحدة، بيشتغل لوقت محدود. التطبيق بتاعك بيتأكد إن العميل هو فعلًا اللي بيقول عليه، ويعمل اللينك، ويديهوله. والعميل بينزّل الملف من Cloud Storage على طول، والـ bucket بيفضل private.

<div dir="ltr">

```bash
gcloud storage sign-url gs://BUCKET_NAME/invoices/1001.pdf --duration=10m \
    --impersonate-service-account=SA_EMAIL
```

</div>

اللينك بيتوقّع من service account، وميقدرش يعمل أكتر من اللي الـ account ده يقدر يعمله. هنا الـ service account لازم يكون يقدر يقرا الـ object، وانت لازم يبقى عندك عليه الـ role بتاعة Service Account Token Creator، زي EP-04. وفي التطبيق الحقيقي، الكود بيعمل نفس الحاجة بالـ library بتاعة Cloud Storage.

وخليك فاكر:

- **أي حد معاه اللينك يقدر يستخدمه**، سواء كان هو اللي انت عملته عشانه أو لأ. فخليه قصير على قد الحاجة. والحد الأقصى 7 أيام، أو 12 ساعة بالأمر اللي فوق.
- ممكن يسمح بتنزيل أو برفع.
- بيشتغل حتى والـ public access prevention شغال، لأنك انت اللي اديت الـ access ده بقصد.

### الـ Signed policy documents

الـ signed URL بتاع الرفع بيحدد الملف رايح فين، بس مش بيخليك تتحكم في حاجات كتير في الملف نفسه. لو زوار الموقع بتاعك بيرفعوا صور من form، فانت عايز تتأكد إن مش جايلك فيديو 50 GB.

الـ **signed policy document** بيتحط جوه الـ form بتاع الرفع، وفيه الشروط اللي الرفع لازم يحققها: نوع الملف، وأصغر وأكبر حجم، والاسم بيبدأ بإيه، والـ form هينتهي إمتى. ولو الرفع كسر أي شرط منهم، الـ Cloud Storage بيرفضه.

![طريقتين تدي بيهم access من غير account. الأولى الـ signed URL، لـ object واحد ولوقت قصير: رقم 1، عميل معندوش Google account بيطلب من التطبيق بتاعك الفاتورة بتاعته، ورقم 2، التطبيق بيتأكد من العميل، ويوقّع URL بالـ service account بتاعه، ويبعتله URL بيشتغل 10 دقايق، ورقم 3، العميل بينزّل invoices/1001.pdf على طول من الـ private bucket. وبعد 10 دقايق، نفس الـ URL بيترفض، ولحد وقتها، أي حد معاه يقدر يستخدمه. والتانية الـ signed policy document، للي الزائر مسموحله يرفعه: الزائر بيستخدم form رفع على الموقع بتاعك، وجواه الـ signed document، والـ document بيقول إن الـ bucket هو my-shop-reviews، والاسم بيبدأ بـ photos/ والنوع image/jpeg، والحجم من 1 byte لـ 5 MB، وصالح لحد الساعة 14:30 النهارده، والملف بيوصل للـ bucket بس لو حقق الشروط دي كلها. والطريقتين بيسيبوا الـ bucket نفسه private.](images/signed-url.drawio.svg)

باختصار: الـ IAM للفريق بتاعك وللتطبيقات بتاعتك، والـ signed URLs عشان تدي حد ملف واحد، والـ signed policy documents عشان تخلي الزوار يرفعوا من form.

## جرّب بنفسك

محتاج project عليه billing، زي اللي عملناه في EP-02. وكل اللي هنا بيكلف أقل بكتير من سنت واحد. غيّر `BUCKET_NAME` لاسم من عندك، زي `PROJECT_ID-ep08`.

اعمل bucket في region واحدة، ومعاه الـ uniform access والـ public access prevention:

<div dir="ltr">

```bash
gcloud storage buckets create gs://BUCKET_NAME --location=europe-west3 \
    --uniform-bucket-level-access --public-access-prevention
```

</div>

شوف هو متظبط إزاي. دوّر على الـ location، والـ default class (وهو `STANDARD`)، والـ soft delete، اللي شغال مع إنك عمرك ما طلبته:

<div dir="ltr">

```bash
gcloud storage buckets describe gs://BUCKET_NAME
```

</div>

ارفع نفس الملف الصغير مرتين، مرة زي ما هو ومرة كـ Nearline:

<div dir="ltr">

```bash
echo "hello from EP-08" > hello.txt
gcloud storage cp hello.txt gs://BUCKET_NAME/notes/new.txt
gcloud storage cp hello.txt gs://BUCKET_NAME/notes/old.txt --storage-class=NEARLINE
```

</div>

اعمل list للـ bucket. هتشوف <code dir="ltr">notes/</code>، وشكلها زي folder:

<div dir="ltr">

```bash
gcloud storage ls gs://BUCKET_NAME
```

</div>

ودلوقتي اعمل list للـ objects نفسها. مفيش folder، فيه بس objects اتنين اسمهم بيبدأ بـ <code dir="ltr">notes/</code>، في classes مختلفة:

<div dir="ltr">

```bash
gcloud storage objects list "gs://BUCKET_NAME/**" --format="table(name, storage_class, size)"
```

</div>

جرّب تخلي الـ bucket يبقى public:

<div dir="ltr">

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
    --member=allUsers --role=roles/storage.objectViewer
```

</div>

هيفشل بـ error رقمه 412، لأن الـ public access prevention شغال.

بعد كده، احفظ الـ rules اللي في جزء الـ lifecycle في ملف اسمه `lifecycle.json`، وحطها على الـ bucket، واقراها تاني:

<div dir="ltr">

```bash
gcloud storage buckets update gs://BUCKET_NAME --lifecycle-file=lifecycle.json
gcloud storage buckets describe gs://BUCKET_NAME --format="json(lifecycle_config)"
```

</div>

مفيش حاجة هتتنقل النهارده، لأن الـ objects بتاعتك عمرها كام دقيقة. وتقدر تشوف نفس الـ rules في الـ console، في تاب **Lifecycle** بتاع الـ bucket.

نضّف ورا نفسك. الأمر ده بيمسح الـ objects وبعدين الـ bucket:

<div dir="ltr">

```bash
gcloud storage rm --recursive gs://BUCKET_NAME
```

</div>

انت مسحت `old.txt` في أول يوم ليه، فهتدفع على 30 يوم Nearline. على 17 byte، ده ولا حاجة. أما على 17 TB، فكان هيبقى أكتر من 200 دولار.

## الخلاصة

- الـ disks هي block storage، للـ operating systems والـ databases. والـ Cloud Storage هو object storage، لأي نوع ملفات، وبتوصله عن طريق HTTPS من غير VM.
- الـ object هو ملف ومعاه الـ metadata بتاعته، لحد 5 TiB. والـ objects عايشة جوه buckets، والـ buckets عايشة جوه project. وأسامي الـ buckets مش بتتكرر على Google Cloud كلها، وأسامي الـ objects مش بتتكرر جوه الـ bucket بتاعها.
- مفيش folders حقيقية. الـ slash جزء من الاسم.
- الـ bucket اللي في region واحدة بيستحمل إن zone تقع. والـ dual-region والـ multi-region بيستحملوا إن region كاملة تقع. وفي الـ dual-region انت اللي بتختار الـ regions الاتنين، وهو الأغلى.
- بتدفع على الـ storage والـ operations والـ data retrieval والـ network. والـ objects اللي مسحتها by default بتتحفظ وبتدفع عليها 7 أيام كمان.
- الأربع classes هما الـ Standard والـ Nearline والـ Coldline والـ Archive. كل ما الـ class يبقى أبرد، التخزين يرخص والقراءة تغلى. وكلهم بيردّوا في milliseconds.
- الـ Nearline والـ Coldline والـ Archive ليهم حد أدنى لمدة التخزين: 30 و 90 و 365 يوم. لو مسحت قبلها، برضه بتدفع عليها كلها.
- الـ lifecycle rules بتنقل الـ objects أو تمسحها على حسب العمر والاسم والحجم وغيرهم. والـ age بيتحسب من يوم الرفع، والـ rules بتمشي كمان على الـ objects اللي موجودة بالفعل، والـ objects بتتنقل لـ classes أبرد بس.
- الـ Autoclass بينقل كل object على حسب آخر مرة اتقرا فيها، وبيرجّعه للـ Standard مع أول قراءة. و by default مش بيعدّي الـ Nearline.
- سيب الـ public access prevention شغال، واستخدم الـ uniform bucket-level access، وادي الـ roles بالـ IAM. ولو فيه ملفات محتاجة access مختلف، حطها في bucket تاني.
- الـ signed URL بيدي أي حد معاه access على object واحد لوقت محدود، لحد 7 أيام. والـ signed policy document بيتحكم في اللي الزوار يقدروا يرفعوه من form.

## اختبر نفسك

1. التطبيق بتاعك بيخزّن الـ database بتاعته وصور المستخدمين. أنهي فيهم يروح على disk، وأنهي يروح على Cloud Storage؟
2. بتحاول تعمل bucket اسمه `images`، وبيتقالك إن الاسم مش متاح، بس مفيش bucket بالاسم ده في الـ project بتاعك. ليه؟
3. هل `2026/reports/jan.pdf` موجود جوه folder اسمه `reports`؟
4. كل الـ VMs بتاعتك في `europe-west3`، وبتقرا داتا كتير من bucket. هتختار أنهي نوع location؟
5. فيه region كاملة وقعت. أنهي buckets هتفضل شغالة؟
6. مين بيكلف أكتر لكل GB، الـ dual-region ولا الـ multi-region؟
7. عندك 1 TB في الـ Standard، والمستخدمين بينزّلوه كله مرة في الشهر عن طريق الإنترنت. أنهي جزء من الفاتورة أكبر؟
8. عندك backups بتقراها مرة في السنة، ده لو قريتها، وبتحتفظ بيها تلات سنين. أنهي class؟
9. حطيت ملف في الـ Archive عشان هو الأرخص، ومسحته بعد أسبوع. هتدفع على كام يوم؟
10. هل بياخد ساعات عشان ترجّع ملف من الـ Archive؟
11. فيه lifecycle rule بتنقل الـ objects للـ Nearline لما الـ age يبقى 30. وعندك ملف عمره 31 يوم، والناس بتفتحه كل يوم. إيه اللي هيحصله؟
12. فيه lifecycle rule نقلت ملف من الـ Nearline للـ Coldline بعد 20 يوم بس في الـ Nearline. هتدفع على الـ 10 أيام اللي فاضلين؟
13. الـ Autoclass شغال بالـ settings الافتراضية، ومحدش قرا object معين لمدة سنة. هو في أنهي class؟ وإيه اللي يحصل لما حد يفتحه؟
14. الـ IAM policy بتاعة الـ bucket فيها الفريق بتاعك بس، بس فيه حد من برّه يقدر يقرا واحد من الملفات. إزاي؟
15. فيه عميل محتاج ينزّل ملف واحد private، ومعندوش Google account. تديله إيه؟
16. الـ public access prevention شغال. هل الـ signed URL لسه بيشتغل؟

<details>
<summary>الإجابات</summary>

1. الـ database تروح على disk، لأنها بتغيّر أجزاء صغيرة من الملفات بتاعتها طول الوقت. والصور تروح على Cloud Storage.
2. أسامي الـ buckets مش بتتكرر على Google Cloud كلها، وفيه حد تاني واخد الاسم ده.
3. لأ. مفيش folders، فيه بس object اسمه كله `2026/reports/jan.pdf`. والـ console بس هي اللي بتعرضه كأنه folders. (إلا لو الـ bucket متشغّل عليه الـ hierarchical namespace.)
4. الـ bucket يبقى في region واحدة، وهي `europe-west3`. ده الأسرع للـ VMs دي، والـ traffic بينهم ببلاش، وهو الأرخص.
5. الـ buckets اللي dual-region واللي multi-region، والـ buckets اللي في regions تانية.
6. الـ dual-region.
7. الـ network. تخزين 1 TB بيكلف حوالي 23 دولار في الشهر، وإنك تبعته برّه على الإنترنت بيكلف حوالي 120 دولار.
8. الـ Archive. هي نادرًا ما بتتقري، وبتقعد أكتر بكتير من الحد الأدنى اللي هو 365 يوم.
9. على 365 يوم.
10. لأ. كل الـ classes بتردّ في milliseconds. اللي مختلف في الـ Archive هو سعر القراءة.
11. هيتنقل للـ Nearline برضه، لأن الـ age بيتحسب من يوم الرفع. ومن ساعتها، كل قراءة عليها تكلفة retrieval. الـ Autoclass كان هيسيبه في الـ Standard.
12. لأ. لما lifecycle rule هي اللي تغيّر الـ class، مفيش تكلفة مسح بدري، والـ 20 يوم دول بيتحسبوا من الـ 90 بتوع الـ Coldline. لو كنت غيّرت الـ class بنفسك، كنت هتدفع على الـ 10 أيام.
13. في الـ Nearline، لأن الـ Autoclass by default بيقف هناك. ولما حد يفتحه، بيرجع للـ Standard.
14. الـ bucket بيستخدم الـ fine-grained access، والملف عليه ACL بتدخّل الشخص ده. وأي نظام من الاتنين كفاية. والـ uniform access كان هيمنع ده. (وممكن كمان يكون معاه signed URL، أو عنده role على الـ project كله.)
15. الـ signed URL اللي بينتهي بسرعة.
16. أيوه. الـ public access prevention بيمنع `allUsers` و `allAuthenticatedUsers`، مش الـ signed URLs.

</details>

## الجاي

الجزء الجاي (EP-09) هو الجزء التاني من الـ Cloud Storage: الـ encryption والـ object versioning والـ retention policies.

---

<sub>روابط مفيدة: [نظرة عامة على الـ Cloud Storage](https://docs.cloud.google.com/storage/docs/introduction) · [الـ Buckets](https://docs.cloud.google.com/storage/docs/buckets) · [الـ Objects](https://docs.cloud.google.com/storage/docs/objects) · [الـ locations بتاعة الـ buckets](https://docs.cloud.google.com/storage/docs/locations) · [الـ Availability والـ durability](https://docs.cloud.google.com/storage/docs/availability-durability) · [الـ Storage classes](https://docs.cloud.google.com/storage/docs/storage-classes) · [الأسعار](https://cloud.google.com/storage/pricing) · [الـ Soft delete](https://docs.cloud.google.com/storage/docs/soft-delete) · [الـ Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle) · [الـ Autoclass](https://docs.cloud.google.com/storage/docs/autoclass) · [التحكم في الـ access](https://docs.cloud.google.com/storage/docs/access-control) · [الـ Public access prevention](https://docs.cloud.google.com/storage/docs/public-access-prevention) · [الـ Uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access) · [الـ IAM roles بتاعة Cloud Storage](https://docs.cloud.google.com/storage/docs/access-control/iam-roles) · [الـ Signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls) · [الـ Signed policy documents](https://docs.cloud.google.com/storage/docs/authentication/signatures#policy-document)</sub>

</div>
