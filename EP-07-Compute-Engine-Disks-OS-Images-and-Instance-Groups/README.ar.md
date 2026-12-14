<div dir="rtl" lang="ar">

# الـ Disks والـ OS Images والـ Instance Groups، الحلقة (EP-07)

**عربي** | [English](README.md)

في EP-06 اخترنا الـ machine type: يعني الـ VM هتاخد كام vCPU وقد إيه memory. بس الـ VM محتاجة أكتر من كده. محتاجة disk تعمل منه boot وتشيل عليه الداتا بتاعتها، و operating system على الـ disk ده، وغالبًا شوية software متنزلين قبل ما تبقى مفيدة في حاجة. ولما VM واحدة تشتغل معاك، غالبًا هتحتاج كذا واحدة زيها بالظبط.

الجزء ده بيغطي أنواع الـ disks اللي الـ Compute Engine بيقدمها وكل نوع ينفع لإيه، والـ boot disks والـ OS images (الـ public والـ custom)، والـ startup scripts اللي بتجهّز الـ VM وهي بتقوم، والـ instance groups، الـ managed والـ unmanaged، اللي بتخليك تشغّل VMs كتير كأنهم حاجة واحدة. وفي الآخر، طريقة بسيطة تختار بيها بين VMs لوحدها (standalone)، و unmanaged group، و managed group.

## الـ Disks

كل VM ليها disk واحد على الأقل، وهو الـ **boot disk**، اللي شايل الـ operating system وبيعمل boot للـ VM. وتقدر تضيف disks تانية للداتا بتاعتك. والـ VM بتشوفهم كأنهم drives عادية: بتعملهم format وبتعملهم mount زي الـ disk اللي في اللابتوب بتاعك. (والـ docs بتقول disk و volume و block storage، والتلاتة معناهم واحد.)

والـ disks نوعين:

- الـ **Durable disks**، يعني الـ Persistent Disk والـ Hyperdisk. دول مش جوه السيرفر اللي شغالة عليه الـ VM بتاعتك. هما موجودين في أنظمة الـ storage بتاعة Google، وبيوصلوا للـ VM عن طريق الـ network بتاعة Google. والداتا بتاعتك بتفضل موجودة لما الـ VM تقف، وحتى لما الـ VM تتمسح، لو سبت الـ disk. وتقدر تفك الـ disk، يعني تعمله detach، وتركّبه على VM تانية، وتاخدله snapshots، وتكبّره وهو شغال.
- الـ **Temporary disks**، يعني الـ Local SSD. ودي متركبة فعليًا في السيرفر اللي شايل الـ VM بتاعتك. هي الأسرع، بس الداتا اللي عليها مش بتعيش أكتر من الـ VM.

### الـ Local SSD

الـ Local SSD قاعد جنب الـ VM على طول، ومفيش network في النص، فبيديك أعلى IOPS وأقل latency. والتمن إن الداتا اللي عليه مربوطة بالـ VM:

- بتفضل موجودة لو عملت reboot للـ guest OS، وفي الـ live migration، يعني لما Google تنقل الـ VM بتاعتك لـ host تاني عشان الـ maintenance.
- وبتضيع لما توقف الـ VM أو تمسحها، ولما Spot VM تتاخد منك، ولما الـ host يقع والـ disk ميرجعش في الوقت المحدد.

فالـ Local SSD معمول للداتا اللي عادي تضيع: الـ caches، والـ scratch space وانت بتعالج حاجة، والملفات المؤقتة زي الـ `tempdb` بتاع SQL Server. وفيه كمان شوية قواعد: بتضيف الـ Local SSD وانت بتعمل الـ VM بس، مش بعد كده أبدًا؛ ومينفعش يبقى boot disk؛ ومينفعش تاخدله snapshots؛ والـ shared-core types زي `e2-small` مينفعش يبقى معاها Local SSD. وبييجي في disks حجمها ثابت، كل واحد 375 GiB في machine series كتير، ولو محتاج مساحة أكتر بتركّب كذا واحد.

### أنواع الـ Persistent Disk

الـ Persistent Disk هو الـ durable disk الكلاسيكي، وليه أربع أنواع:

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">النوع</th><th align="right" style="text-align:right">اسمه في gcloud</th><th align="right" style="text-align:right">مبني على</th><th align="right" style="text-align:right">ينفع لإيه</th></tr>
</thead>
<tbody>
<tr><td>الـ Standard</td><td><code>pd-standard</code></td><td>الـ HDD</td><td>الـ backups والأرشيف، والقراءة والكتابة المتتابعة (sequential) للداتا الكبيرة. وهو الأرخص لكل GB</td></tr>
<tr><td>الـ Balanced</td><td><code>pd-balanced</code></td><td>الـ SSD</td><td>أغلب الشغل، والـ boot disks. وبيوازن بين السعر والـ performance</td></tr>
<tr><td>الـ SSD، واسمه كمان performance</td><td><code>pd-ssd</code></td><td>الـ SSD</td><td>الـ databases والتطبيقات اللي عليها ضغط ومحتاجة latency قليلة و IOPS أكتر</td></tr>
<tr><td>الـ Extreme</td><td><code>pd-extreme</code></td><td>الـ SSD</td><td>الـ databases الكبيرة جدًا زي SAP HANA أو Oracle. وانت اللي بتحدد الـ IOPS. وموجود على machine series قليلة بس</td></tr>
</tbody>
</table>

من الـ standard للـ extreme، السعر بيزيد والـ performance كمان. والـ performance بتاع الـ disk بيتقاس بتلات حاجات:

- الـ **IOPS**: الـ disk يقدر يعمل كام عملية read و write في الثانية.
- الـ **Throughput**: يقدر ينقل داتا قد إيه في الثانية، بالـ MB/s.
- الـ **Latency**: العملية الواحدة بتاخد وقت قد إيه.

وفيه حاجة لازم تعرفها عن الـ Persistent Disk: الـ performance بتاعه بيكبر مع حجمه. الـ disk الأكبر بياخد IOPS و throughput أكتر، لحد الـ limits بتاعة الـ VM. فساعات بتكبّر الـ disk عشان السرعة، مش عشان المساحة.

![نوعين من الـ disks على مقياس بيبدأ من التكلفة الأقل لكل GB على الشمال لحد الـ performance الأعلى على اليمين. الـ Persistent Disk هو الـ durable، وبيوصل للـ VM عن طريق الـ network بتاعة Google: الـ Standard (يعني pd-standard، وهو HDD) للـ backups والأرشيف والقراءة والكتابة المتتابعة للداتا الكبيرة، والـ Balanced (يعني pd-balanced، وهو SSD) لأغلب الشغل والـ boot disks، والـ SSD (يعني pd-ssd) للـ databases والتطبيقات اللي عليها ضغط ومحتاجة latency قليلة، والـ Extreme (يعني pd-extreme، وهو SSD) للـ databases الكبيرة جدًا، وانت اللي بتحدد الـ IOPS، وموجود على machine series قليلة. والـ Local SSD قاعد جوه الـ host: للـ caches والـ scratch space، والداتا بتضيع لما الـ VM تقف أو تتمسح. وتحت، الـ Hyperdisk، الجيل الأحدث من الـ durable disks: بتنصح بيه Google في أي مكان الـ machine series بتدعمه، والـ series الأحدث زي C4 و N4 مبتاخدش غيره، وانت بتختار الحجم، ولوحدهم الـ IOPS والـ throughput. وأنواعه: الـ Balanced لأغلب الشغل، والـ Balanced HA على zones اتنين، والـ Extreme لأعلى IOPS، والـ Throughput للـ analytics، والـ ML للداتا اللي VMs كتير بتقراها.](images/disk-types.drawio.svg)

### الـ Hyperdisk، الجيل الأحدث

الجدول ده هو الصورة الكلاسيكية. أما الجيل الأحدث من الـ durable disks عند Google فاسمه **Hyperdisk**، و Google بقت بتنصح بيه في أي مكان الـ machine series بتاعتك بتدعمه. والـ series الأحدث، زي C4 و N4، مبتاخدش غير Hyperdisk، أما القديمة زي E2 و N2 فبتستخدم Persistent Disk.

الفرق الكبير: في الـ Persistent Disk، الـ performance بييجي مع الحجم. أما في الـ Hyperdisk، فانت بتختار الحجم، وبتختار لوحدهم الـ IOPS والـ throughput اللي عايزهم، وتقدر تغيّر الـ performance والـ disk شغال. والأنواع:

- الـ **Hyperdisk Balanced**: لأغلب الشغل والـ boot disks. وده الاختيار الافتراضي.
- الـ **Hyperdisk Extreme**: أعلى IOPS، للـ databases الأكبر.
- الـ **Hyperdisk Throughput**: بيديك throughput عالي بسعر قليل، للـ analytics زي Hadoop أو Spark، وللداتا الباردة اللي نادرًا ما بتتقري (cold data).
- الـ **Hyperdisk ML**: لداتا الـ machine learning اللي VMs كتير بتقراها في نفس الوقت.
- الـ **Hyperdisk Balanced High Availability**: يعني Hyperdisk Balanced متنسخ في zones اتنين (هنتكلم عن ده تحت على طول).

والـ [disk docs](https://docs.cloud.google.com/compute/docs/disks) فيها كل machine series بتدعم أنهي أنواع disks.

### الـ Zonal ولا الـ regional

زي الـ VM بالظبط، الـ disk ليه مكان عايش فيه:

- الـ **zonal disk** عايش في zone واحدة، والـ VM اللي متركب عليها لازم تبقى في نفس الـ zone. و Google بتوزع الداتا بتاعته على drives حقيقية كتير في الـ zone دي، فلو drive واحد باظ، مفيش حاجة بتضيع. بس لو الـ zone كلها وقعت، الـ disk مش هتعرف توصله لحد ما الـ zone ترجع.
- الـ **regional disk** متنسخ في zones اتنين جوه نفس الـ region، بشكل synchronous: يعني كل write بتروح للنسختين قبل ما تتحسب إنها خلصت. والـ VM بتاعتك شغالة في واحدة من الـ zones دول. ولو الـ zone دي وقعت، بتشغّل VM في الـ zone التانية وتعمل force-attach للـ disk عليها، وتلاقي الداتا كلها موجودة. وده اسمه regional Persistent Disk، وبيشتغل مع VMs من نوع E2 و N1 و N2 و N2D، أو Hyperdisk Balanced High Availability في الـ series الأحدث.

الـ regional disk بيكلف الضعف لكل GB مقارنة بالـ zonal، والـ writes بتبقى أبطأ شوية، لأن كل واحدة لازم توصل لـ zones اتنين. ويستاهل للتطبيقات الـ stateful اللي لازم تستحمل إن zone تقع، زي database الشغل كله معتمد عليها.

![فيه region اسمها europe-west3، وفيها zones اتنين. في zone a، فيه zonal disk: الـ vm-1 بتقرا منه وتكتب عليه، والـ VM اللي في zone b متقدرش تستخدمه. ولو zone a وقعت، الـ disk مش هيتوصله لحد ما الـ zone ترجع. وتحت، regional disk: يعني disk واحد ليه نسخة في كل zone. الـ vm-1 اللي في zone a بتقرا وتكتب على النسخة اللي في zone a، وكل write بتروح كمان للنسخة اللي في zone b، وفيه standby VM في zone b تقدر تعمل force-attach للـ disk لو zone a وقعت. والـ regional disk بيكلف الضعف لكل GB مقارنة بالـ zonal، والـ writes بتبقى أبطأ شوية.](images/zonal-regional-disks.drawio.svg)

### ينفع كذا VM يشتركوا في disk واحد؟

في العادي، الـ disk بيبقى متركب على VM واحدة، بتقرا منه وتكتب عليه. وتقدر تشارك الـ disk بطريقتين:

- الـ **Read-only mode**: كذا VM بيركبوا نفس الـ disk، ومحدش فيهم يقدر يكتب عليه. ودي مفيدة للداتا اللي VMs كتير محتاجة تقراها، زي dataset أو ملفات مرجعية.
- الـ **Multi-writer mode**: كذا VM بيقروا ويكتبوا على نفس الـ disk في نفس الوقت. والـ Hyperdisk Balanced بيدعمه، لحد 8 VMs، ومحتاج software معمول مخصوص للـ disks المشتركة، زي cluster file system أو database معمولة كـ cluster. أما الـ file systems العادية زي ext4 أو NTFS فهتبوّظ الداتا.

والـ read-only setting بيتطبق على كل VM الـ disk متركب عليها. يعني مينفعش VM واحدة تكتب والباقيين يقروا بس. ولو VMs كتير محتاجين يتشاركوا ملفات بيكتبوا فيها، فالـ file share زي Filestore، أو bucket في Cloud Storage، غالبًا أداة أحسن من disk مشترك.

## الـ Boot disks والـ OS images

الـ boot disk محتاج operating system عليه، وده بالظبط شغل الـ **OS image**. الـ image هي template للـ boot disk. لما بتعمل VM، بتختار image، والـ Compute Engine بيعمل منها boot disk جديد للـ VM دي.

### الـ Public images

كل project يقدر يستخدم الـ **public images** بتاعة Google، وهي بتغطي تقريبًا كل OS معروف: توزيعات Linux زي Debian و Ubuntu و Rocky Linux و Red Hat Enterprise Linux و SUSE، و Windows Server. و Google والـ open source communities وشوية vendors بيحدّثوها باستمرار، وبتنزل versions جديدة بانتظام، ومنها لما يبقى فيه security fix مهم. وفيه منهم، زي Red Hat و SUSE و Windows Server، اسمهم premium images: يعني بيزودوا license fee على سعر الـ VM.

الـ boot disk by default بيبقى نفس حجم الـ image اللي اخترتها. مثلًا الـ Debian image حجمها 10 GB، فبتاخد boot disk حجمه 10 GB إلا لو طلبت أكبر. ولو محتاج مساحة أكتر، حدد حجم أكبر وانت بتعمل الـ VM، أو اعمل resize للـ disk بعدين.

والـ images متقسمة لـ **image families**. والـ family، زي `debian-12` اللي في project اسمه `debian-cloud`، دايمًا بتشاور على أحدث image فيها مش deprecated. فلما تعمل VM من family، بتاخد آخر version من غير ما تدور على اسمها بالظبط.

وتقدر تتفرج عليهم في صفحة **Images** في الـ console، أو تعرضهم بـ `gcloud compute images list`.

### الـ Custom images

افترض إنك عملت VM من public image، ونزّلت الـ packages بتاعتك، وظبطت كل حاجة، وجرّبت التطبيق بتاعك. ودلوقتي محتاج خمس VMs تانيين زيها بالظبط. ممكن تعيد كل خطوة خمس مرات، أو ممكن تحفظ الـ boot disk ده كـ **custom image**، وتعمل منها الـ VMs الجاية، وكل حاجة جاهزة عليها.

تقدر تعمل custom image من:

- الـ disk، حتى لو متركب على VM شغالة. بس وقّف الـ VM الأول لو تقدر، عشان محدش يكتب على الـ disk وانت بتاخد الـ image.
- الـ snapshot بتاعة disk.
- أي image تانية في الـ project بتاعك.
- أي image حد عملك share عليها من project تاني.
- ملف image رفعته على Cloud Storage، زي disk عملته export من الـ data center بتاعك.

وبالـ gcloud، من disk:

<div dir="ltr">

```bash
gcloud compute images create IMAGE_NAME \
    --source-disk=DISK_NAME --source-disk-zone=ZONE \
    --family=FAMILY --storage-location=LOCATION
```

</div>

- الـ `--storage-location` هو الـ region أو الـ multi-region اللي الـ image هتتخزن فيه، زي `europe-west3` أو `eu`. ولو سبته، الـ Compute Engine بيختار أقرب multi-region للـ source.
- الـ `--family` بيضيف الـ image لـ image family بتاعتك انت. ولما تعمل version جديدة من الـ image، حطها في نفس الـ family، وأي VM أو template بيستخدم الـ family هياخد الـ version الجديدة. ولو الـ version الجديدة فيها مشكلة، اعملها deprecate، والـ family هترجع تشاور على اللي قبلها.
- الـ custom image تبع الـ project بتاعك، وبتدفع مبلغ صغير كل شهر عشان تخزينها.

![من public image لـ custom image. الـ public image اللي اسمها debian-12، من project اسمه debian-cloud بتاع Google، بنعمل منها VM اسمها web-1. وعلى الـ web-1 بننزّل Apache، ونظبط التطبيق، ونجرّبه لحد ما يشتغل. وبعدين بنوقفها ونشغّل images create، فتطلع custom image اسمها web-server-v1، في family اسمها web-server، ومتخزنة في europe-west3. ومن الـ image دي بنعمل VMs جديدة، web-2 و web-3 و web-4، بتقوم جاهزة من أول boot. ومصادر تانية للـ custom image: snapshot لـ disk، أو image تانية في الـ project بتاعك، أو image متشاركة من project تاني، أو ملف image حطيته في Cloud Storage.](images/custom-images.drawio.svg)

## الـ Startup scripts

الطريقة العادية عشان تجهّز VM: تعملها، وتعمل SSH عليها، وتشغّل الأوامر اللي بتنزّل التطبيق بتاعك وتظبطه. ده كويس مرة واحدة. بس لو بتعمل VMs كتير، أو محتاج نفس التجهيزات على كذا واحدة، كتابة نفس الأوامر كل مرة بتبقى مملة بسرعة، وعاجلًا أو آجلًا حد هينسى خطوة.

والـ **startup script** بيعمل ده بدالك. بتكتب الأوامر مرة واحدة، وتربطها بالـ VM، والـ Compute Engine بيشغّلها لما الـ VM تعمل boot. ولحد ما تتصل بيها، بتلاقي كل حاجة جاهزة. والـ script ده بينزّل الـ Apache web server، وبيعمل صفحة بتقول hello باسم الـ VM:

<div dir="ltr">

```bash
#! /bin/bash
apt-get update
apt-get install -y apache2
echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

</div>

وبتربط الـ startup script عن طريق الـ **metadata** بتاعة الـ VM، ودي مجموعة settings على شكل key و value موجودة في كل VM. وفيه تلات طرق:

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">الطريقة</th><th align="right" style="text-align:right">الـ flag في gcloud</th><th align="right" style="text-align:right">ملاحظات</th></tr>
</thead>
<tbody>
<tr><td>تبعت النص على طول</td><td><code>--metadata=startup-script='...'</code></td><td>لحد 256 KB</td></tr>
<tr><td>من ملف على جهازك</td><td><code>--metadata-from-file=startup-script=FILE</code></td><td>لحد 256 KB. والـ gcloud بيقرا الملف ويحط النص بتاعه في الـ metadata</td></tr>
<tr><td>من object في Cloud Storage</td><td><code>--metadata=startup-script-url=gs://BUCKET/FILE</code></td><td>ممكن يبقى أكبر. ونسخة واحدة الفريق كله يقدر يستخدمها</td></tr>
</tbody>
</table>

ولو استخدمت طريقة Cloud Storage، الـ service account بتاع الـ VM (من EP-04) لازم يبقى عنده permission يقرا الـ object ده.

حاجات خليها في بالك:

- الـ script بيشتغل كـ **root**، فمش محتاج `sudo` جواه.
- وبيشتغل مع **كل boot**، مش أول مرة بس. فاكتبه بحيث لو اشتغل مرتين ميعملش مشكلة. تنزيل package متنزلة أصلًا مفيهوش مشكلة، أما إضافة نفس السطر لملف config مع كل boot ففيها.
- فيه برنامج صغير على الـ VM اسمه الـ guest agent، هو اللي بيقرا الـ script من الـ metadata ويشغّله. وده بييجي متنزل على كل الـ public images. أما الـ images اللي بتعملها import من برا Google Cloud فلازم تنزّله عليها الأول.
- أي حد يقدر يغيّر الـ script، أو الـ object اللي هو متخزن فيه في Cloud Storage، يقدر يشغّل أوامر كـ root على الـ VM بتاعتك أول ما تعمل boot تاني. فاحميه زي أي code رايح production.
- عشان تشوف الـ script طبع إيه، اعمل SSH على الـ VM وشغّل `sudo journalctl -u google-startup-scripts.service`. وعشان تشغّله تاني من غير reboot، شغّل `sudo google_metadata_script_runner startup`.

![تلات طرق تدي بيها الـ VM startup script. تبعته على طول بـ --metadata=startup-script، أو من ملف على جهازك بـ --metadata-from-file=startup-script=startup.sh، والاتنين بيروحوا لـ key في الـ metadata بتاعة الـ VM اسمه startup-script. أو من object في Cloud Storage بـ --metadata=startup-script-url=gs://BUCKET/startup.sh، وده بيروح لـ key اسمه startup-script-url. ولما الـ VM تعمل boot، الـ guest agent بتاعها بيقرا الـ script ويشغّله، زي bash script بيعمل apt-get update وبينزّل apache2، وبعدين باقي تجهيزات التطبيق بتاعك. وبيشتغل كـ root، مع كل boot. ومن غيره، هتعمل SSH على كل VM وتكتب نفس الأوامر، وتتمنى محدش ينسى خطوة.](images/startup-scripts.drawio.svg)

الـ startup scripts والـ custom images بيعملوا شغل شبه بعض، وبيمشوا مع بعض كويس. الـ startup script مرن، بس بيشتغل مع كل boot وده بياخد وقت، وبيعتمد إن الـ package servers تبقى متاحة. أما الـ custom image فبتقوم جاهزة، بس لازم تعيد بناها مع كل تغيير. والطريقة المنتشرة إنك تحط الحاجات التقيلة اللي مش بتتغير كتير في custom image، وتسيب startup script قصير للحاجات اللي بتختلف من VM للتانية.

## الـ Instance groups

لحد دلوقتي، كل VM كانت standalone: بتعملها، وتختار الـ image والـ startup script بتوعها، وتهتم بيها بنفسك. أما الـ **instance group** فهي مجموعة VMs بتديرهم كأنهم حاجة واحدة. وفيه نوعين: managed و unmanaged.

### الـ Instance templates

الـ managed group بتبدأ من **instance template**: يعني configuration محفوظة لـ VM، فيها الـ machine type، والـ image، والـ disks، والـ network، والـ labels، والـ startup script، وباقي الحاجات. هي وصفة، مش VM. ومفيش حاجة بتشتغل لحد ما حاجة تستخدمها. مثلًا:

- الـ machine type `n2-standard-2`
- الـ Debian 12 image، أو الـ custom image بتاعتك
- الـ boot disk حجمه 10 GB، و data disk حجمه 50 GB
- وكمان startup script

وفيه حاجتين لازم تعرفهم عن الـ templates:

- مينفعش تعدّل template بعد ما يتعمل. ولو عايز تغيّر حاجة، اعمل template جديد (ممكن تبدأ من نسخة من القديم)، وخلّي الـ group تستخدمه.
- الـ template يا إما **regional**، يعني ينفع في الـ region بتاعته بس، يا إما **global**، يعني ينفع في أي مكان. و Google بتنصح بالـ regional templates، إلا لو محتاج نفس الـ template في كذا region.

والـ templates مش للـ groups بس. تقدر كمان تعمل منها VM واحدة، أو reservation (اللي شفناها في EP-06).

### الـ Managed instance groups، أو الـ MIGs

الـ **managed instance group**، أو الـ MIG، بتعمل مجموعة VMs متطابقة من template واحد وبتشغّلهم. بتقول "عايز 10 VMs من الـ template ده"، والـ MIG بتعملهم، كلهم بنفس الـ machine type والـ image والـ configuration. وبعد كده بتفضل تهتم بيهم:

- الـ **Autoscaling**. الـ group بتكبر لما الضغط يزيد وبتصغر لما يقل، بين حد أدنى وحد أقصى لعدد الـ VMs انت اللي بتحددهم. وتقدر تمشي على استخدام الـ CPU، أو الـ traffic اللي جاي من load balancer، أو metric تختارها في Cloud Monitoring، أو schedule. ولما الـ traffic يعلى الصبح، بتتضاف VMs، ولما يقل بالليل، بيتشالوا، وبتبطّل تدفع عليهم.
- الـ **Automatic repair**. لو VM في الـ group وقفت، أو عملت crash، أو اتعملها preempt (لو كانت Spot VM)، أو اتمسحت من أي حد غير الـ MIG، الـ MIG بتعملها تاني، بنفس الاسم ونفس الـ template.
- الـ **Application-based autohealing**. ممكن الـ VM تبقى شغالة والتطبيق اللي عليها واقف (frozen). ومع **health check**، الـ MIG بتكلم التطبيق بتاعك كل شوية، مثلًا على URL زي `/health`. ولو VM فضلت تفشل في الـ check، الـ MIG بتعملها من جديد.
- الـ **Automatic updates**. عشان تنزّل version جديدة من التطبيق أو الـ OS، بتدي الـ MIG template جديد، وهي بتبدّل الـ VMs بالتدريج، كام واحدة في المرة، فالتطبيق يفضل شغال طول الوقت. ودي اسمها **rolling update**، وانت بتتحكم في عدد الـ VMs اللي ممكن تتبدل في نفس الوقت. وتقدر كمان تحدّث كام VM بس الأول، ودي اسمها **canary**، وتتأكد إنهم تمام قبل ما تحدّث الباقي.
- الـ **Load balancing**. الـ MIG ممكن تقف ورا load balancer، وهو بيوزّع الـ traffic على كل الـ VMs بتاعتها.
- إنك تعمل **GPU VMs مرة واحدة**. فيه شغل، زي الـ training بتاع AI model، محتاج عدد معين من الـ GPU VMs مع بعض. والـ **resize request** بيطلب من الـ MIG تعملهم كلهم في نفس اللحظة، أول ما الـ capacity تبقى موجودة، بدل ما تعمل شوية دلوقتي والباقي بعدين.

والـ MIGs ليها شكلين على حسب المكان:

- الـ **zonal MIG** بتحط كل الـ VMs بتاعتها في zone واحدة، وتشيل لحد 1,000 VM.
- الـ **regional MIG** بتوزّع الـ VMs بتاعتها على كذا zone في region واحدة، تلاتة by default، وتشيل لحد 2,000 VM. ولو zone وقعت، الـ VMs اللي في الـ zones التانية بتكمّل شغل.

يعني الـ regional MIG بتديك availability أعلى ومساحة أكبر في نفس الوقت. والـ zonal MIG تنفع لما الـ VMs لازم تفضل في zone واحدة، مثلًا عشان تبقى قريبة من حاجة zonal معتمدة عليها، أو لما إنك تستحمل وقوع zone مش مطلوب.

وليها نوعين على حسب اللي بيحصل للداتا بتاعتها:

- الـ **stateless MIG** هي النوع العادي. الـ VMs بتاعتها مش شايلة حاجة مهمة: لما واحدة تتعمل من جديد، بسبب repair أو update، الـ disks بتاعتها بتتعمل جديدة من الـ template. والـ web frontends والـ APIs والـ workers اللي بياخدوا jobs من queue أمثلة كويسة. والـ stateless MIGs بس هي اللي ينفع تعمل autoscale.
- الـ **stateful MIG** بتحافظ على الـ state بتاع كل VM لما تتعمل من جديد: الاسم بتاعها، والـ disks، والـ metadata، وحتى الـ IP addresses. ودي للتطبيقات زي الـ databases أو الـ monoliths القديمة، وبرضه بتاخد automatic repair و rolling updates وكذا zone.

والـ instance groups نفسها ببلاش. انت بتدفع على الـ VMs والـ disks اللي جواها.

![على الشمال instance template: الـ machine فيها e2-small، والـ image هي web-server، والـ disk حجمه 10 GB، والـ script هو startup.sh. والـ MIG بتعمل كل VM من الـ template ده. والـ regional MIG بتوزّع VMs متطابقة على تلات zones، هما europe-west3-a و b و c. في zone a، بتتضاف VM جديدة لما الضغط يزيد. وفي zone b، الـ VMs بتتحدث لـ v2 كام واحدة في المرة. وفي zone c، فيه VM عملت crash، والـ MIG بتعملها من جديد. والـ load balancer بيبعت traffic لكل الـ VMs. وتحت، أربع features: الـ autoscaling بيضيف VMs لما الضغط يزيد وبيشيلهم لما يقل، بين حد أدنى وحد أقصى. والـ automatic repair بيرجّع أي VM وقفت أو عملت crash أو اتمسحت، بنفس الاسم ونفس الـ template. والـ autohealing بيستخدم health check بيكلم التطبيق بتاعك، ولو التطبيق بطّل يرد بيعمل الـ VM من جديد. والـ rolling updates بتبدّل الـ VMs بـ template جديد كام واحدة في المرة، فالتطبيق يفضل شغال. والـ zonal MIG بتشيل لحد 1,000 VM في zone واحدة، والـ regional MIG لحد 2,000 VM في كذا zone، تلاتة by default.](images/managed-instance-group.drawio.svg)

### الـ Unmanaged instance groups

الـ **unmanaged instance group** هي group من VMs انت عملتهم بنفسك، واحدة واحدة، وضفتهم للـ group بإيدك. ومش جايين من template، فممكن يبقوا كلهم مختلفين: machine types مختلفة، و images مختلفة، و settings مختلفة.

تخيل تطبيق كل جزء فيه محتاج machines مختلفة خالص: GPU VMs بتشغّل machine learning models، و VMs فيها memory كتير بتحوّل الفيديوهات (transcoding)، و VM صغيرة general-purpose للـ backend. مفيش template واحد ينفع لكلهم. وأشهر سبب تحط فيه VMs زي دول في unmanaged group هو إنك تعملهم load balancing: الـ load balancer يقدر يبعت traffic للـ group كأنها backend واحد.

والحاجة اللي بتتنازل عنها، مقارنة بالـ MIG، هي كل الـ automation: مفيش instance template، ولا autoscaling، ولا automatic repair أو autohealing، ولا rolling updates. والـ scaling بإيدك: انت اللي بتضيف VMs وتشيلها. ومفيش multi-zone كمان. كل الـ VMs اللي في الـ group لازم تبقى في نفس الـ zone ونفس الـ VPC network ونفس الـ subnet. والـ group تقدر تشيل لحد 2,000 VM.

فالـ unmanaged group مش مناسبة للتطبيقات اللي محتاجة high availability أو scaling. هي للـ VMs اللي بتديرها بنفسك وعايز تتعامل معاهم كـ group.

![انت بتعمل كل VM بنفسك، وبعدين تضيفها للـ group. وجوه zone واحدة، europe-west3-a، فيه unmanaged instance group شايلة تلات VMs مختلفين: e2-medium شغال عليها Debian، و n2-standard-4 شغال عليها Ubuntu، و n2-highmem-8 شغال عليها Windows Server. والـ load balancer بيستخدم الـ group كـ backend. اللي بتاخده: الـ VMs ممكن تبقى كلها مختلفة، والـ group تنفع target للـ load balancers، وبتشيل لحد 2,000 VM. واللي مش بتاخده: مفيش instance template، ولا autoscaling، ولا repair أو autohealing، ولا rolling updates، و zone واحدة بس. وكل الـ VMs لازم يبقوا في نفس الـ zone ونفس الـ VPC network ونفس الـ subnet.](images/unmanaged-instance-group.drawio.svg)

## تختار إيه: standalone VMs ولا unmanaged group ولا MIG

شوية أسئلة عن الشغل بتاعك، بالترتيب، بيوصّلوك للاختيار الصح.

**السؤال الأول: الشغل محتاج أي حاجة من دول؟**

- إن الـ VMs يبقى ليها machine types أو images مختلفة
- عناوين IP ثابتة على الـ VMs
- تحكم في إمتى الـ VMs تقوم وتقف، مثلًا توقفهم كل weekend عشان توفر
- تحكم في الـ VMs اللي بتقع، مثلًا تسيب VM بايظة واقفة عشان تعرف إيه اللي حصل
- إنك تعمل وتمسح الـ VMs بالـ scripts أو الـ tools بتاعتك

لو محتاج، الـ MIG هتبقى عائق قدامك، فاستخدم **standalone VMs**. ولو لازم يتوزعوا على كذا zone عشان الـ availability، خليهم standalone. ولو ينفع يبقوا كلهم في zone واحدة وعايز تحطهم ورا load balancer، ضيفهم لـ **unmanaged instance group**.

ولو ولا حاجة من دول تفرق معاك، استخدم **MIG**، وكمّل على السؤالين الجايين.

**السؤال التاني: التطبيق stateful؟** لو كل VM شايلة داتا لازم تفضل موجودة لما الـ VM تتعمل من جديد، استخدم **stateful MIG**. ولو لأ، استخدم **stateless MIG**، ودي كمان تقدر تعمل autoscale.

**السؤال التالت: لازم يفضل شغال لو zone وقعت؟** لو أيوه، خليها **regional MIG**. ولو لأ، الـ **zonal MIG** كفاية.

![شجرة قرار. هل الشغل محتاج أي حاجة من دول: VMs بـ machine types أو images مختلفة، أو IP addresses ثابتة، أو تحكم في تشغيل وإيقاف الـ VMs، أو تحكم في الـ VMs اللي بتقع، أو إنك تعمل VMs بالـ scripts أو الـ tools بتاعتك؟ لو أيوه: هل محتاجين يبقوا في كذا zone؟ لو أيوه، standalone VMs بتديرها واحدة واحدة وتوزعها على الـ zones، ولو لأ، unmanaged instance group في zone واحدة، وغالبًا ورا load balancer. ولو إجابة السؤال الأول لأ، استخدم MIG واسأل: التطبيق stateful؟ لو أيوه، stateful MIG بتحافظ على الـ disks والاسم والـ IPs بتاعة كل VM، ولو لأ، stateless MIG الـ disks بتاعتها جاية من الـ template وتقدر تعمل autoscale. وبعدين: لازم يفضل شغال لو zone وقعت؟ لو أيوه، regional MIG في كذا zone ولحد 2,000 VM، ولو لأ، zonal MIG في zone واحدة ولحد 1,000 VM.](images/choose-deployment.drawio.svg)

## جرّب بنفسك

محتاج project فيه الـ Compute Engine API شغال، زي اللي عملناه في EP-02. وكل اللي تحت بيستخدم VMs صغيرة من نوع `e2-small` في `europe-west3`، وهيكلفك كام سنت لو نضّفت ورا نفسك في الآخر.

اعرض أنواع الـ disks اللي تقدر تستخدمها في zone معينة. هتلاقي أنواع الـ Persistent Disk، والـ `local-ssd`، وأنواع الـ Hyperdisk الموجودة هناك:

<div dir="ltr">

```bash
gcloud compute disk-types list --filter="zone:europe-west3-a"
```

</div>

دوّر على أحدث image في الـ family اللي اسمها `debian-12`، وشوف حجمها. الأمر بيطبع اسم الـ image و `10`، يعني الـ VM اللي هتتعمل منها هتاخد boot disk حجمه 10 GB by default:

<div dir="ltr">

```bash
gcloud compute images describe-from-family debian-12 \
    --project=debian-cloud --format="value(name, diskSizeGb)"
```

</div>

دلوقتي هنعمل web server صغير. احفظ الـ startup script اللي فوق في ملف اسمه `startup.sh`. ولو انت على Windows، احفظه بـ LF line endings (في VS Code، دوس على `CRLF` في الـ status bar واختار `LF`)، لأن Linux مش هيعرف يشغّل script فيه Windows line endings. وبعدين اعمل VM بيه:

<div dir="ltr">

```bash
gcloud compute instances create web-1 \
    --zone=europe-west3-a --machine-type=e2-small \
    --image-family=debian-12 --image-project=debian-cloud \
    --metadata-from-file=startup-script=startup.sh
```

</div>

استنى دقيقة لحد ما تعمل boot وتشغّل الـ script، وبعدين هات الصفحة من جوه الـ VM. أول مرة، الـ gcloud هيعملك SSH key. (وتقدر كمان تدوس **SSH** جنب الـ VM في الـ console وتشغّل `curl -s localhost` هناك.)

<div dir="ltr">

```bash
gcloud compute ssh web-1 --zone=europe-west3-a --command="curl -s localhost"
```

</div>

هيطبع `<h1>Hello from web-1</h1>`.

حوّل الـ boot disk ده لـ custom image. وقّف الـ VM الأول، عشان محدش يكتب على الـ disk وانت بتاخد الـ image. والـ boot disk اسمه نفس اسم الـ VM:

<div dir="ltr">

```bash
gcloud compute instances stop web-1 --zone=europe-west3-a

gcloud compute images create web-server-v1 \
    --source-disk=web-1 --source-disk-zone=europe-west3-a \
    --family=web-server --storage-location=europe-west3
```

</div>

بعد كده هنعمل regional instance template بيستخدم الـ family اللي اسمها `web-server`. الـ Apache موجود أصلًا في الـ image، فالـ startup script بتاع الـ template وراه مهمة واحدة بس: يكتب صفحة فيها اسم كل VM، مع كل boot. (والـ image مش بتاخد معاها الـ startup script بتاع `web-1`: ده متخزن في الـ metadata بتاعة `web-1`، مش على الـ disk بتاعها.)

<div dir="ltr">

```bash
gcloud compute instance-templates create web-template \
    --instance-template-region=europe-west3 \
    --machine-type=e2-small --image-family=web-server \
    --metadata=startup-script='echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html'
```

</div>

اعمل regional MIG فيها اتنين VMs من الـ template ده. وحط ID الـ project بتاعك مكان `PROJECT_ID`:

<div dir="ltr">

```bash
gcloud compute instance-groups managed create web-mig \
    --region=europe-west3 --size=2 \
    --template=projects/PROJECT_ID/regions/europe-west3/instanceTemplates/web-template
```

</div>

اعرض الـ VMs بتاعتها. أساميهم بتبدأ بـ `web-mig-`، وهما في zones مختلفة:

<div dir="ltr">

```bash
gcloud compute instance-groups managed list-instances web-mig --region=europe-west3
```

</div>

جرّب واحدة منهم، باسم و zone من اللستة دي. هتقولك hello باسمها هي:

<div dir="ltr">

```bash
gcloud compute ssh VM_NAME --zone=ZONE --command="curl -s localhost"
```

</div>

دلوقتي اكسر حاجة. امسح واحدة من الـ VMs اللي في الـ group بنفسك، كأنها ماتت:

<div dir="ltr">

```bash
gcloud compute instances delete VM_NAME --zone=ZONE
```

</div>

شغّل `list-instances` تاني بعد دقيقة أو اتنين. الـ MIG خدت بالها، والـ VM رجعت، بنفس الاسم.

شغّل الـ autoscaling: من 2 لـ 4 VMs، وتضيف VMs لما متوسط استخدام الـ CPU يعدّي 60%. ومن غير traffic، الـ group هتفضل على 2:

<div dir="ltr">

```bash
gcloud compute instance-groups managed set-autoscaling web-mig \
    --region=europe-west3 \
    --min-num-replicas=2 --max-num-replicas=4 \
    --target-cpu-utilization=0.6
```

</div>

نضّف ورا نفسك، بالترتيب ده. مسح الـ group بيمسح الـ VMs بتاعتها، وبعدين الـ template، والـ image، وأول VM:

<div dir="ltr">

```bash
gcloud compute instance-groups managed delete web-mig --region=europe-west3
gcloud compute instance-templates delete web-template --region=europe-west3
gcloud compute images delete web-server-v1
gcloud compute instances delete web-1 --zone=europe-west3-a
```

</div>

## الخلاصة

- كل VM ليها boot disk عليه الـ OS بتاعها، وتقدر تضيف disks تانية للداتا.
- الـ durable disks، يعني الـ Persistent Disk والـ Hyperdisk، بيوصلوا للـ VM عن طريق الـ network. والداتا بتعيش أكتر من الـ VM، وتقدر تفكهم وتنقلهم وتاخدلهم snapshots. أما الـ Local SSD فقاعد في الـ host: هو الأسرع، بس الداتا اللي عليه بتضيع لما الـ VM تقف أو تتمسح.
- أنواع الـ Persistent Disk، من الأرخص للأسرع: الـ standard (يعني HDD)، والـ balanced، والـ SSD، والـ extreme. والـ performance بتاعهم بيكبر مع حجمهم.
- الـ Hyperdisk هو الجيل الأحدث. و Google بتنصح بيه لو الـ machine series بتاعتك بتدعمه، والـ series الأحدث مبتاخدش غيره، وبتحدد الـ performance بتاعه لوحده بعيد عن حجمه.
- الـ zonal disk عايش في zone واحدة. والـ regional disk متنسخ synchronous على zones اتنين، فبيستحمل وقوع zone، وبيكلف الضعف.
- الـ disk ممكن يتشارك في read-only mode، أو في multi-writer mode على الـ Hyperdisk Balanced، بس عمره ما يبقى VM واحدة بتكتب والباقيين بيقروا.
- الـ OS image هي template للـ boot disk. والـ public images بتغطي توزيعات Linux المعروفة و Windows Server، والـ image families بتشاور على آخر version، والـ boot disk by default بيبقى بحجم الـ image.
- الـ custom image بتحفظ boot disk انت مجهّزه، فالـ VMs الجديدة تقوم جاهزة. وحط الـ versions بتاعتها في image family بتاعتك.
- الـ startup script، سواء بعته على طول أو من ملف أو من Cloud Storage، بيشتغل كـ root مع كل boot.
- الـ instance template هو configuration محفوظة لـ VM ومينفعش تتعدل. والـ MIG بتعمل منه VMs متطابقة، ومعاها autoscaling و automatic repair و autohealing و rolling updates و load balancing.
- الـ zonal MIG بتشيل لحد 1,000 VM في zone واحدة، والـ regional MIG لحد 2,000 في كذا zone. والـ stateless MIGs تقدر تعمل autoscale، والـ stateful MIGs بتحافظ على الـ disks والاسم والـ metadata والـ IPs بتاعة كل VM.
- الـ unmanaged group بتشيل VMs انت عملتهم بنفسك، وممكن يبقوا كلهم مختلفين، في zone واحدة، وغالبًا عشان تعملهم load balancing. ومفيهاش أي حاجة من الـ automation بتاعة الـ MIG.
- لو محتاج VMs مختلفة، أو IPs ثابتة، أو تحكم كامل في الـ VMs بنفسك، استخدم standalone VMs أو unmanaged group. وغير كده، MIG: يا stateful يا stateless، ويا zonal يا regional.

## اختبر نفسك

1. فيه batch job محتاجة scratch space سريع جدًا، والداتا ممكن تترمي لما الـ job تخلص. هتستخدم أنهي disk؟
2. إيه اللي بيحصل للداتا اللي على Local SSD لما تعمل reboot للـ VM؟ ولما توقفها؟
3. هتختار أنهي نوع Persistent Disk للـ boot disk بتاع web server عادي؟
4. الـ Persistent Disk بتاعك بطيء، بس فيه مساحة فاضية كتير. تعمل إيه؟
5. بتعمل VM من نوع C4. ينفع تديها disk من نوع `pd-balanced`؟
6. فيه database لازم تستحمل إن الـ zone بتاعتها تقع، من غير ما تضيع writes خلصت خلاص. هتستخدم أنهي نوع disk، وتعمل إيه لما الـ zone تقع؟
7. ينفع VM A تكتب على disk، و VMs B و C يقروا منه في نفس الوقت؟
8. عملت VM من الـ image family اللي اسمها `debian-12` من غير ما تختار حجم الـ disk. الـ boot disk بتاعها حجمه قد إيه؟
9. قول تلات حاجات ينفع تعمل منها custom image.
10. الـ startup script بتاعك بيضيف سطر لملف config. وبعد كام reboot، لقيت السطر متكرر خمس مرات في الملف. ليه؟
11. الـ web server اللي على VM من VMs الـ MIG واقف (frozen)، بس الـ VM نفسها لسه شغالة. مين هياخد باله، وإيه اللي هيحصل؟
12. إيه الفرق بين الـ zonal MIG والـ regional MIG؟
13. ينفع الـ stateful MIG تعمل autoscale؟
14. عندك تلات VMs موجودين، كل واحدة machine type مختلف، في zone واحدة، وعايز load balancer يبعت traffic لهم كلهم. هتستخدم إيه؟
15. الفريق بتاعك بيوقف الـ VMs كل جمعة بالليل ويشغّلهم يوم الاتنين، عشان يوفر. تستخدم MIG ولا standalone VMs؟

<details>
<summary>الإجابات</summary>

1. الـ Local SSD. هو الأسرع، وضياع الداتا هنا مش مشكلة.
2. بتفضل موجودة بعد الـ reboot. ولما توقف الـ VM، الداتا بتضيع by default.
3. الـ Balanced (يعني `pd-balanced`)، وده الاختيار المعتاد للـ boot disks ولأغلب الشغل.
4. كبّر الـ disk. الـ performance بتاع الـ Persistent Disk بيكبر مع الحجم، لحد الـ limits بتاعة الـ VM. أو انقل لنوع أسرع، زي الـ SSD Persistent Disk، أو للـ Hyperdisk اللي بتحدد فيه الـ performance على طول.
5. لأ. الـ C4 بتدعم Hyperdisk بس، فهتستخدم Hyperdisk Balanced.
6. الـ regional disk: يعني regional Persistent Disk، أو Hyperdisk Balanced High Availability. كل write بتتنسخ synchronous على zones اتنين. ولما الـ zone بتاعة الـ VM تقع، بتعمل force-attach للـ disk على VM في الـ zone التانية.
7. لأ. في الـ read-only mode، محدش من الـ VMs يقدر يكتب. وفي الـ multi-writer mode، كلهم يقدروا، وده محتاج software معمول للـ disks المشتركة.
8. نفس حجم الـ image، يعني 10 GB.
9. أي تلاتة من دول: disk، أو snapshot، أو image تانية في الـ project بتاعك، أو image متشاركة من project تاني، أو ملف image في Cloud Storage.
10. الـ startup scripts بتشتغل مع كل boot، مش أول مرة بس. والمفروض الـ script يتأكد إن السطر مش موجود قبل ما يضيفه.
11. الـ health check، لو الـ MIG متظبط عليها autohealing. الـ VM بتفضل تفشل في الـ check، فالـ MIG بتعملها من جديد.
12. الـ zonal MIG بتحط الـ VMs بتاعتها في zone واحدة وتشيل لحد 1,000. والـ regional MIG بتوزعهم على كذا zone في region، تلاتة by default، وتشيل لحد 2,000، وبتكمّل شغل لو zone وقعت.
13. لأ. الـ autoscaling للـ stateless MIGs بس.
14. الـ unmanaged instance group فيها التلات VMs، وتستخدمها كـ backend للـ load balancer.
15. الـ standalone VMs. التحكم في تشغيل وإيقاف الـ VMs واحد من الأسباب اللي تخليك ماتستخدمش MIG.

</details>

## الجاي

الجزء الجاي هو [EP-08، عن الـ buckets والـ storage classes والـ lifecycle management في Cloud Storage](../EP-08-Cloud-Storage-Buckets-Objects-Classes-and-Lifecycle-Management/README.ar.md).

---

<sub>روابط مفيدة: [اختيار نوع الـ disk](https://docs.cloud.google.com/compute/docs/disks) · [الـ Persistent Disk](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) · [الـ Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/hyperdisks) · [الـ Local SSD](https://docs.cloud.google.com/compute/docs/disks/local-ssd) · [الـ Regional disks](https://docs.cloud.google.com/compute/docs/disks/high-availability-regional-persistent-disk) · [مشاركة الـ disks بين الـ VMs](https://docs.cloud.google.com/compute/docs/disks/sharing-disks-between-vms) · [الـ OS images](https://docs.cloud.google.com/compute/docs/images) · [الـ Custom images](https://docs.cloud.google.com/compute/docs/images/create-custom) · [الـ Startup scripts على Linux](https://docs.cloud.google.com/compute/docs/instances/startup-scripts/linux) · [الـ Instance templates](https://docs.cloud.google.com/compute/docs/instance-templates) · [الـ Instance groups](https://docs.cloud.google.com/compute/docs/instance-groups) · [الـ Stateful MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/stateful-migs) · [الـ Autoscaling](https://docs.cloud.google.com/compute/docs/autoscaler) · [اختيار طريقة الـ deployment](https://docs.cloud.google.com/compute/docs/choose-compute-deployment-option)</sub>

</div>
