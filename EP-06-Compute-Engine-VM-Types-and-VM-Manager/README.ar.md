<div dir="rtl" lang="ar">

# الـ Compute Engine وأنواع الـ VMs والـ VM Manager، الحلقة (EP-06)

**عربي** | [English](README.md)

بعد ما خلصنا الـ IAM، وصلنا لأول خدمة compute: الـ **Compute Engine**. دي بتديك virtual machines، أو VMs، شغالة على سيرفرات Google، وحاجات كتير في Google Cloud مبنية فوقها. أي حاجة محتاج تشغلها، من script صغير بيشتغل مرة في الأسبوع، لحد application كبير أو model بتاع machine learning بتعمله training، تقدر تشغلها على Compute Engine.

الجزء ده بيغطي الـ Compute Engine بيديك إيه، وأنواع الـ VMs متقسمة ومتسمية إزاي، وتختار الحجم الصح إزاي، والطرق المختلفة اللي تاخد بيها VM وتدفع تمنها (يعني on-demand و Spot والـ reservations والـ discounts)، والـ sole-tenant nodes، وفي الآخر الـ VM Manager، اللي بيهتم بالـ OS على VMs كتير مرة واحدة.

## الـ Compute Engine هو IaaS

نفتكر بسرعة الـ VM بتشتغل إزاي. السيرفر الحقيقي (physical server) عليه OS بتاعه، اسمه الـ **host OS**، وفوقه بيشتغل **hypervisor**. والـ hypervisor بيقسم الـ CPUs والـ memory والـ disks بتوع السيرفر على كذا virtual machine. وكل VM بياخد OS لوحده، اسمه الـ **guest OS**، وفوقه الـ libraries والـ runtimes اللي التطبيق بتاعك محتاجها، وبعدين التطبيق نفسه. ولو الـ VMs حاجة جديدة عليك، يستاهل تقرا مقدمة صغيرة عن الـ virtualization الأول. هنا هنركز على Google Cloud بتعملها إزاي.

الـ Compute Engine هو الـ **Infrastructure as a Service**، أو IaaS، بتاع Google Cloud. يعني Google بتهتم بكل اللي تحت الـ VM: الـ hardware، والـ host OS، والـ hypervisor، والـ data centers، والـ network اللي بينهم. وانت بتاخد الـ VM وتختار الـ OS بتاعها، ومن هنا ورايح هي مسؤوليتك: تعمل patch للـ OS، وتنزّل اللي محتاجه، وتشغّل التطبيق بتاعك، وتقرر أنهي ports مفتوحة.

![سيرفر حقيقي واحد في data center بتاع Google. تحت، الـ hardware والـ host OS والـ hypervisor بتديرهم Google، ومعاهم الـ data centers والكهربا والتبريد والـ network. وفوقهم شغالين تلات VMs، كل واحدة فيها guest OS وlibraries وruntimes والتطبيق بتاعك. ودول بتوعك انت: تحديثات الـ OS والـ security patches، والـ packages اللي بتنزّلها، والتطبيق والداتا بتاعته، وأنهي ports مفتوحة، والـ machine type والـ disks اللي بتختارها.](images/iaas-layers.drawio.svg)

الخط ده مهم. لو الـ OS اللي على الـ VM بتاعتك فيه ثغرة ومحدش عمله patch، دي مسؤوليتك انت، مش مسؤولية Google. والـ VM Manager، اللي في آخر الجزء ده، بيساعدك في الحتة دي بالظبط.

## الـ Machine families والـ series والـ types

الـ Compute Engine بيقدّم أشكال كتير جدًا من الـ VMs، ومتقسمة على تلات مستويات:

- الـ **Machine family**: مجموعة machines معمولة لنوع معين من الشغل، زي general-purpose أو memory-optimized.
- الـ **Machine series**: كل family جواها كذا series، زي E2 و N2 و C3. الحرف بيقولك الـ series دي مركزة على إيه، والرقم هو الجيل (generation): يعني N1 أقدم من N2، والرقم الأعلى غالبًا معناه CPUs أحدث.
- الـ **Machine type**: عدد ثابت من الـ vCPUs وكمية ثابتة من الـ memory جوه series معينة، زي `n2-standard-4`. وده اللي بتختاره فعلًا وانت بتعمل VM.

### الـ families

الـ machines اللي من نوع **General-purpose** بتعمل توازن بين الـ CPU والـ memory والسعر، وبتناسب أغلب التطبيقات: الـ web servers والـ app servers، والـ backends بتاعة الموبايل، والـ microservices، والـ machines بتاعة الـ dev والـ test، والـ databases الصغيرة والمتوسطة. ولو مش متأكد، ابدأ من هنا. وجوه الـ family دي، الـ E2 هي الأرخص وكويسة للشغل العادي اليومي، والـ N series (زي N2 و N4) متوازنة ومرنة، والـ C series (زي C3 و C4) بتديك performance أعلى وثابتة أكتر.

أما باقي الـ families فهي للشغل اللي فيه resource واحد أهم من الباقي:

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">الـ Family</th><th align="right" style="text-align:right">بتاخد إيه</th><th align="right" style="text-align:right">تنفع لإيه</th><th align="right" style="text-align:right">أمثلة على الـ series</th></tr>
</thead>
<tbody>
<tr><td>الـ Compute-optimized</td><td>أعلى performance لكل core</td><td>الـ HPC، والـ game servers، والـ batch jobs اللي محتاجة CPU كتير</td><td>الـ C2 و H3 و H4D</td></tr>
<tr><td>الـ Memory-optimized</td><td>memory أكتر بكتير لكل vCPU، توصل لكذا TB</td><td>الـ databases الكبيرة اللي شغالة في الـ memory زي SAP HANA، والـ analytics</td><td>الـ M3 و M4 و X4</td></tr>
<tr><td>الـ Storage-optimized</td><td>local SSD سريع وكتير لكل vCPU</td><td>الـ SQL والـ NoSQL databases، والـ search، وتحليل الداتا</td><td>الـ Z3 و Z4D</td></tr>
<tr><td>الـ Accelerator-optimized</td><td>معاها GPUs</td><td>الـ training والتشغيل بتوع الـ ML models، وتحويل الفيديو، والـ rendering</td><td>الـ A3 و A4 و G2 و G4</td></tr>
<tr><td>الـ Network-optimized</td><td>network bandwidth عالي جدًا</td><td>الـ network appliances والـ security appliances، والـ databases اللي عليها I/O كتير</td><td>الـ C4N و M4N</td></tr>
</tbody>
</table>

![الـ General-purpose هي نقطة البداية: توازن بين الـ CPU والـ memory والسعر، وفيها series زي E2 و N1 و N2 و N2D و N4 و C3 و C4 و T2D، وتنفع للـ web servers والـ app servers والـ microservices والـ dev والـ test والـ databases الصغيرة والمتوسطة. وتحتها الـ families المتخصصة. الـ Compute-optimized (زي C2 و H3 و H4D) فيها أسرع cores. والـ Memory-optimized (زي M3 و M4 و X4) فيها memory كتير لكل vCPU. والـ Storage-optimized (زي Z3 و Z4D) فيها local SSD سريع وكتير. والـ Accelerator-optimized (زي A3 و A4 و G2 و G4) معاها GPUs. والـ Network-optimized (زي C4N و M4N) فيها network bandwidth عالي جدًا.](images/machine-families.drawio.svg)

الـ series بتختلف عن بعض في الـ CPU platform اللي شغالة عليه، وأقصى عدد vCPUs وأقصى memory توصلهم، والنسبة بين الـ memory والـ vCPUs، والـ disks اللي بتدعمها، والـ network bandwidth، والسعر. ماتحاولش تحفظهم، لأن اللستة بتتغير كل ما series جديدة تنزل. المطلوب إنك تفهم كل family معمولة لإيه، وتعرف تدور فين. والـ [machine families guide](https://docs.cloud.google.com/compute/docs/machine-resource) فيه جدول بكل الـ series.

### إزاي تقرا اسم الـ machine type

اسم الـ machine type ليه تلات أجزاء: الـ series، وبعدها الـ predefined type، وبعدها عدد الـ vCPUs. خد مثلًا `n2-standard-4`:

- الجزء `n2` هو الـ series.
- والجزء `standard` هو الـ predefined type، وده اللي بيحدد هتاخد memory قد إيه لكل vCPU.
- والجزء `4` هو عدد الـ vCPUs.

يعني `n2-standard-4` فيها 4 vCPUs و 16 GB memory. ومثال تاني: `c3-standard-22` فيها 22 vCPUs، ولأنها `standard` فيها 88 GB memory.

ودي الـ predefined types، من الأقل للأكتر في الـ memory لكل vCPU:

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right">الـ Type</th><th align="right" style="text-align:right">الـ memory لكل vCPU</th></tr>
</thead>
<tbody>
<tr><td><code>highcpu</code></td><td>من 1 لـ 3 GB، وغالبًا 2</td></tr>
<tr><td><code>standard</code></td><td>من 3 لـ 7 GB، وغالبًا 4</td></tr>
<tr><td><code>highmem</code></td><td>من 7 لـ 12 GB، وغالبًا 8</td></tr>
<tr><td>الـ <code>megamem</code> و <code>hypermem</code> و <code>ultramem</code></td><td>من 12 GB لحد 31 GB، وأغلبها في الـ memory-optimized series</td></tr>
</tbody>
</table>

![الاسم n2-standard-4 متقسم لتلات أجزاء. الـ n2 هو الـ series: يعني general-purpose، من الـ N series، الجيل التاني. والـ standard هو الـ predefined type، وده بيحدد الـ memory لكل vCPU، وفي الـ standard حوالي 4 GB. والـ 4 هو عدد الـ vCPUs، فـ 4 في 4 GB يبقوا 16 GB memory. وتحت، الـ predefined types من الأقل للأكتر في الـ memory لكل vCPU: الـ highcpu حوالي 2 GB، والـ standard حوالي 4، والـ highmem حوالي 8، والـ megamem حوالي 14، والـ hypermem حوالي 16، والـ ultramem من 24 لـ 31.](images/machine-type-name.drawio.svg)

وفيه نوعين كمان هتشوفهم:

- الـ **Custom machine types**. لو مفيش predefined type مناسب، الـ N series والـ E series بيخلوك تختار عدد الـ vCPUs وكمية الـ memory بالظبط. وبتكلف حوالي 5% زيادة عن نفس الحجم لو كان predefined.
- الـ **Shared-core machine types**، زي `e2-micro` و `e2-small` و `e2-medium`. دي بتتشارك في core واحد حقيقي، وتقدر تستخدم CPU أكتر لفترات قصيرة (burst). رخيصة، وكويسة للتطبيقات الصغيرة اللي عليها traffic خفيف.

### خلي السعر جنب الـ specs

ممكن يبقى فيه machine type اتنين، الاتنين ينفعوا للشغل بتاعك، وسعرهم مختلف جدًا. فلما تقارن، بص على كل واحد بيكلف كام، مش على هو بيديك إيه وبس. وصفحة [أسعار الـ VMs](https://cloud.google.com/compute/vm-instance-pricing) والـ pricing calculator بيساعدوك في ده.

## إزاي تختار الحجم الصح

أول اختيار نادرًا ما بيبقى الاختيار النهائي. شغّل الشغل الحقيقي بتاعك على الـ VM، واعمل load test، وشوف بتتصرف إزاي، وغيّر الـ machine type لو محتاج. وكمّل اعمل كده بعد ما تطلع production كمان، لأن الشغل بيتغير. وخليك مستعد تكتشف إن الـ machine اللي اخترتها مش هي المناسبة.

و Google بتساعدك بنوعين من الـ recommendations، والاتنين ببلاش:

- الـ **Machine type recommendations**، واسمها كمان rightsizing recommendations. الـ Compute Engine بيراقب استخدام الـ CPU والـ memory لكل VM في آخر 8 أيام. لو الـ VM بالكاد بتستخدم اللي معاها، بيقترح machine type أصغر، ولو هي دايمًا على الآخر، بيقترح واحدة أكبر. وهي معتمدة على متوسطات كل 60 ثانية، فالـ spikes القصيرة جدًا مش بتبان فيها.
- الـ **Idle VM recommendations**. الـ Compute Engine بيبص على استخدام الـ CPU والـ network لكل VM في فترة مراقبة (observation period)، وهي 14 يوم by default، ويعلّم على الـ VMs اللي مش بتعمل حاجة تقريبًا، ويقترح إنك توقفها. ودي غالبًا VMs حد عملها عشان test ونسيها.

هتلاقي الاتنين في الـ console، في صفحة **VM instances**، وتقدر كمان تجيبهم بالـ gcloud (شوف [جرّب بنفسك](#جرّب-بنفسك)).

## الـ On-demand والـ Spot والـ reservations

الـ VM عبارة عن **zonal resource**: يعني عايشة في zone واحدة. والـ zone، اللي هي data center واحد أو أكتر زي ما شفنا في EP-01، فيها عدد محدود من السيرفرات. والطريقة اللي بتاخد بيها نصيبك من الـ capacity دي اسمها الـ **provisioning model**.

### الـ On-demand

دي الطريقة العادية، واسمها الـ standard provisioning model. بتطلب VM، ولو الـ zone فيها مكان للـ machine type ده، بتاخدها. وبتدفع على كل ثانية هي شغالة فيها، بعد أول دقيقة، وبتفضل موجودة لحد ما توقفها أو تمسحها.

### الـ Spot VMs

في أي لحظة، الـ zone بيبقى فيها capacity محدش بيستخدمها. والـ Compute Engine بيبيعها كـ **Spot VMs**، بخصم من 60% لحد 91% من سعر الـ on-demand. تخيل تدفع 10% بس من السعر العادي بتاع VM، دي صفقة حلوة جدًا.

بس المشكلة إن الـ Compute Engine يقدر ياخد الـ capacity دي تاني في أي وقت، مثلًا لما عملاء on-demand يحتاجوها. والحكاية دي اسمها **preemption**. الـ VM بتاخد تحذير قصير، لحد 30 ثانية by default، وبعدين الـ Compute Engine يا إما بيوقفها (stop)، وده الـ default، يا إما بيمسحها (delete)، على حسب انت اخترت إيه وانت بتعملها. وكمان الـ Spot VMs مالهاش SLA، ومش بتتنقل لسيرفر تاني وقت الـ maintenance.

فالـ Spot VMs معمولة للشغل اللي ممكن يتقطع ويكمل تاني:

- الـ batch jobs اللي بتعالج داتا على دفعات (batches). لو VM راحت، الـ job بتبطّأ، والدفعة دي بتتعمل تاني بعدين. مفيش حاجة بتضيع، ومحدش مستني النتيجة live.
- الـ CI/CD runners، والـ rendering، والـ simulations.
- بيئات الـ dev والـ test.

ولو استخدمتها صح، حتى في الـ production (زي workers زيادة بتسحب jobs من queue مثلًا)، الـ Spot VMs ممكن تقلل الفاتورة بتاعتك جدًا. بس ماتحطش عليها أي حاجة متستحملش إن الـ VM تختفي فجأة.

وممكن تقابل كمان حاجة اسمها **preemptible VMs**. ودي النسخة القديمة من الـ Spot VMs، وكانت بتتوقف بعد 24 ساعة بالكتير. أما الـ Spot VMs فمالهاش حد أقصى للوقت، فاستخدم Spot لأي حاجة جديدة.

### الـ Reservations

الـ reservations بتحل المشكلة العكسية. فيه machine types عليها طلب كبير جدًا، زي الـ VMs اللي معاها GPUs عشان الـ training بتاع موديلات الـ AI، وساعات الـ zone بيبقى مفيهاش ولا واحدة لما تطلب. افترض إنك خلصت الـ proof of concept بتاعك، وعارف الـ machine type والـ zone اللي محتاجهم، ومش هتقدر تخاطر إنك ماتلاقيهاش. ساعتها بتعمل **reservation**: الـ Compute Engine بيحجز capacity للـ machine type ده في الـ zone دي، ليك انت بس، وتعمل عليها VMs في أي وقت انت عايزه.

- بتدفع على الـ resources المحجوزة بسعر الـ on-demand طول ما الـ reservation موجودة، سواء فيه VMs بتستخدمها أو لأ. ومسح الـ VMs مش بيوقف الحساب، مسح الـ reservation هو اللي بيوقفه.
- لازم الـ capacity تبقى موجودة في اللحظة اللي بتعمل فيها الـ reservation. يعني الـ reservation مش هتحل error بتاع "out of capacity" انت بتقابله دلوقتي.
- ولو محتاج capacity بعدين، زي وقت إطلاق منتج، فيه حاجة اسمها **future reservations** بتخليك تطلبها لتاريخ لحد سنة قدام.
- والـ reservations بتشتغل مع الـ committed use discounts (اللي تحت)، ودي الطريقة اللي بتقلل بيها تكلفتها.

![zone واحدة، وتلات طرق تاخد بيها VM. الـ On-demand: بتطلب VM وبتاخدها لو الـ zone فيها مكان، وبتدفع بالثانية طول ما هي شغالة. والـ Spot: شغالة على الـ capacity الفاضية في الـ zone بخصم من 60% لـ 91%، والـ Compute Engine يقدر ياخدها تاني في أي وقت ويوقفها أو يمسحها. والـ Reservation: capacity محجوزة ليك لـ machine type واحد في الـ zone، وبتدفع عليها كلها بسعر الـ on-demand طول ما الـ reservation موجودة، حتى الحتة اللي مفيش VM بتستخدمها.](images/provisioning-models.drawio.svg)

## الـ Sole-tenant nodes

في العادي، السيرفر الحقيقي اللي تحت الـ VM بتاعتك بيبقى **multi-tenant host**: يعني VMs بتاعة عملاء مختلفين شغالين عليه مع بعض، والـ hypervisor هو اللي بيفصل بينهم. انت عمرك ما بتشوف العملاء التانيين، وهما عمرهم ما بيشوفوك.

أما الـ **sole-tenant node** فهو سيرفر حقيقي مخصوص للـ VMs بتاعة الـ project بتاعك بس. تقدر برضه تشغّل عليه كذا VM بأحجام مختلفة، بس مفيش أي حد غيرك عليه.

طب ليه ممكن تحتاج كده؟

- عشان الـ **Licenses**. فيه software الـ license بتاعه بيتحسب على كل core حقيقي أو كل CPU. وعلى الـ sole-tenant node انت عارف الـ VMs بتاعتك شغالة على أنهي hardware بالظبط وتقدر تتابع الـ cores بتاعته، فتقدر تجيب الـ license بتاعك معاك، ودي اسمها BYOL.
- عشان الـ **Security والـ compliance**. فيه قوانين، غالبًا في البنوك والقطاع الطبي، بتطلب إن الشغل بتاعك يبقى منفصل فعليًا عن شغل أي حد تاني. وانت هنا مش بتشارك الـ hardware مع حد.
- عشان الـ **Performance والتحكم**. مفيش شغل لعميل تاني على نفس الـ hardware، وانت اللي بتقرر أنهي VMs من بتوعك تروح على أنهي node، والـ node بتتعامل إزاي مع الـ maintenance.

والتكلفة: أول ما تعمل node، بتدفع على كل الـ vCPUs والـ memory اللي فيه، سواء الـ VMs بتاعتك ملياه أو لأ، وفوقهم premium بتاع sole-tenancy قيمته 10%. أما الـ VMs اللي بتحطها عليه فمش بتكلف حاجة زيادة.

![على الشمال: multi-tenant host، وده الـ default. سيرفر حقيقي واحد شغال عليه VMs بتاعة العملاء A و B و C، كلهم على نفس الـ hypervisor. وعلى اليمين: sole-tenant node. نفس نوع السيرفر، بس كل VM عليه تبع الـ project بتاعك. والأسباب اللي تخليك تدفع على سيرفر كامل هي الـ licenses اللي بتتحسب بالـ core أو بالـ CPU، وقوانين الـ compliance اللي محتاجة hardware ليك لوحدك، والتحكم في أنهي VMs تتشارك السيرفر وإمتى يتعمله maintenance. وبتدفع على كل vCPU وكل GB في الـ node، وفوقهم 10% premium.](images/sole-tenant.drawio.svg)

## الـ Discounts

الـ Google Cloud بتدي خصومات عشان تشجعك تشغّل الشغل بتاعك عليها لفترة طويلة. وغير الـ Spot، فيه نوعين.

### الـ Committed use discounts، أو الـ CUDs

بتلتزم (commit) إنك هتستخدم Compute Engine لمدة سنة أو 3 سنين، وفي المقابل بتاخد خصم كبير. وفيه نوعين:

- الـ **Resource-based CUDs**. بتلتزم بكمية معينة من الـ resources، زي vCPUs أو memory أو GPUs، في region واحدة. والخصم بيوصل لـ 55% لأغلب الـ machine series، ولـ 70% للـ memory-optimized. والالتزام لـ 3 سنين خصمه أكبر من سنة.
- الـ **Compute flexible CUDs**. هنا بتلتزم بحد أدنى من الصرف في الساعة بدل كمية resources، والخصم ممكن يغطي Compute Engine و GKE و Cloud Run.

وبيتحسب عليك الالتزام كل شهر لحد ما المدة تخلص، سواء استخدمته أو لأ. فالـ CUDs مناسبة للشغل الثابت اللي تقدر تتوقعه: "التطبيق ده هيفضل شغال سنة على الأقل، على حوالي العدد ده من الـ vCPUs، فخلينا نلتزم ونوفر."

### الـ Sustained use discounts، أو الـ SUDs

دي بتيجي لوحدها أوتوماتيك. لما resource يفضل شغال أكتر من 25% من الشهر، بتاخد خصم على كل ساعة زيادة، والخصم بيكبر كل ما يشتغل أكتر. والـ VM اللي بتشتغل الشهر كله بتاخد خصم لحد 20% أو 30%، على حسب الـ series.

بس هي بتتطبق على شوية series قديمة بس: N1 و N2 و N2D و C2 و M1 و M2، ومعاهم الـ sole-tenant nodes من الأنواع دي، والـ GPUs اللي متركبة على VMs من نوع N1. أما الـ series الأحدث زي E2 و C3 و C4 و N4 فمش بتاخد SUDs، والطريقة اللي توفر بيها فيهم هي الـ CUDs. وكمان الاستخدام اللي الـ commitment مغطيه أصلًا مش بياخد SUD فوقه.

<table dir="rtl">
<thead>
<tr><th align="right" style="text-align:right"></th><th align="right" style="text-align:right">الـ Spot VMs</th><th align="right" style="text-align:right">الـ Committed use discounts</th><th align="right" style="text-align:right">الـ Sustained use discounts</th></tr>
</thead>
<tbody>
<tr><td>بتاخده إزاي</td><td>تعمل الـ VM على إنها Spot</td><td>تشتري commitment لسنة أو 3 سنين</td><td>أوتوماتيك، بعد 25% من الشهر</td></tr>
<tr><td>الخصم</td><td>من 60% لـ 91%</td><td>لحد 55%، أو 70% للـ memory-optimized</td><td>لحد 20% أو 30%</td></tr>
<tr><td>المشكلة فيه</td><td>الـ VM ممكن تتاخد منك في أي وقت</td><td>بتدفع حتى لو ماستخدمتهوش</td><td>على N1 و N2 و N2D و C2 و M1 و M2 بس</td></tr>
</tbody>
</table>

## الـ VM Manager

افترض إن الـ project بتاعك بقى فيه عشرات الـ VMs. كل واحدة ليها OS بتاعها، والـ packages بتاعتها، والتطبيقات بتاعتها. وبعدين نزل security patch. من غير أي مساعدة، هتعمل SSH على كل VM، واحدة واحدة، وتنزّله، والموضوع ده بيصعب أكتر مع كل VM بتزود.

الـ **VM Manager** عبارة عن مجموعة أدوات بتدير الـ OS على VMs كتير، Linux و Windows، من مكان واحد. وليه تلات أجزاء:

- الـ **OS inventory management** بيجمع معلومات من كل VM: الـ OS والـ version بتاعه، والـ packages المتنزلة، والـ updates اللي مستنية. فتقدر تشوف بسرعة أنهي VMs ناقصها security patch.
- الـ **Patch** بيطبّق الـ OS patches على VMs كتير مرة واحدة، يا إما دلوقتي حالًا، يا إما على schedule. وبتختار الـ VMs بالـ label أو الـ zone أو الاسم، فتقدر تعمل patch للـ VMs بتاعة الـ test قبل بتوع الـ production، وبيقولك أنهي VMs متحدثة.
- الـ **OS policies** بتخلي الـ VMs بتاعتك على الحالة اللي انت وصفتها: تنزّل packages أو تشيلها، وتخليها متحدثة، وتحط ملفات في أماكنها، وتشغّل scripts. ودي مفيدة للحاجات اللي المفروض تبقى على كل VM، زي monitoring agent أو إعدادات بتتعمل أول ما الـ VM تقوم.

والـ VM Manager شغال عن طريق الـ **OS Config agent**، وده بييجي متنزل على أغلب الـ public images بتاعة Google. ولما تشغّل الـ VM Manager، بيتعمل enable للـ OS Config API في الـ project، والـ agent بيشتغل على الـ VMs. وهو مش ببلاش: أول 100 VM لكل billing account كل شهر ببلاش، وبعد كده فيه رسوم صغيرة بالساعة على كل VM.

![الـ VM Manager على الشمال، ومعاه تلات أدوات. الـ OS inventory management بيجمع الـ version بتاع الـ OS والـ packages المتنزلة والـ updates الموجودة. والـ Patch بيعمل patch للـ OS دلوقتي أو على schedule، على VMs بتختارها بالـ label أو الـ zone أو الاسم. والـ OS policies بتخلي الـ packages والملفات والـ scripts زي ما انت عايزها على كل VM. والتلاتة بيوصلوا للـ VMs بتاعتك عن طريق الـ OS Config agent اللي شغال على كل واحدة. والـ agent بييجي متنزل على أغلب الـ public images، وأول 100 VM ببلاش لكل billing account كل شهر.](images/vm-manager.drawio.svg)

ده كان overview. الـ VM Manager فيه حاجات كتير أكتر من كده، وهتقابله تاني لما يبقى عندك VMs أكتر تهتم بيها.

## جرّب بنفسك

محتاج project فيه الـ Compute Engine API شغال، زي اللي عملناه في EP-02. والـ VM اللي تحت هتكلفك أقل من سنت في الدقايق القليلة اللي هتسيبها فيها.

اعرض الـ machine types بتاعة E2 في zone معينة، ومعاها الـ vCPUs والـ memory:

<div dir="ltr">

```bash
gcloud compute machine-types list \
    --filter="zone:europe-west3-a AND name~^e2-" \
    --format="table(name, guestCpus, memoryMb)"
```

</div>

اتأكد من قاعدة الاسم على machine type واحدة. الأمر ده بيطبع `4` و `16384`، يعني 4 vCPUs و 16 GB:

<div dir="ltr">

```bash
gcloud compute machine-types describe n2-standard-4 \
    --zone=europe-west3-a --format="value(guestCpus, memoryMb)"
```

</div>

اعمل Spot VM صغيرة، تتوقف ومتتمسحش لو الـ Compute Engine خدها:

<div dir="ltr">

```bash
gcloud compute instances create spot-demo \
    --zone=europe-west3-a \
    --machine-type=e2-small \
    --provisioning-model=SPOT \
    --instance-termination-action=STOP
```

</div>

بص على الـ scheduling settings بتاعتها. هتلاقي فيهم `provisioningModel: SPOT` وكمان `instanceTerminationAction: STOP`:

<div dir="ltr">

```bash
gcloud compute instances describe spot-demo \
    --zone=europe-west3-a --format="yaml(scheduling)"
```

</div>

اطلب الـ machine type recommendations في الـ zone دي. على VM جديدة اللستة هتبقى فاضية، لأن الـ Compute Engine محتاج داتا 8 أيام الأول، بس على project فيه VMs قديمة يستاهل تشغّله كل فترة:

<div dir="ltr">

```bash
gcloud recommender recommendations list \
    --project=PROJECT_ID --location=europe-west3-a \
    --recommender=google.compute.instance.MachineTypeRecommender
```

</div>

نضّف ورا نفسك. ومسح الـ VM بيمسح الـ boot disk بتاعها كمان:

<div dir="ltr">

```bash
gcloud compute instances delete spot-demo --zone=europe-west3-a
```

</div>

## الخلاصة

- الـ Compute Engine بيديك VMs على سيرفرات Google. وهو IaaS: يعني Google بتدير الـ hardware والـ host OS والـ hypervisor، وانت بتدير الـ guest OS وكل اللي عليه.
- أشكال الـ VMs متقسمة لـ families (يعني general-purpose، و compute-optimized، و memory-optimized، و storage-optimized، و accelerator-optimized، و network-optimized)، وبعدها series (زي E2 و N2 و C3)، وبعدها machine types.
- اسم الـ machine type عبارة عن series وبعدها predefined type وبعدها عدد الـ vCPUs: يعني `n2-standard-4` فيها 4 vCPUs، ولكل واحد حوالي 4 GB memory.
- ابدأ بالـ general-purpose، وجرّب بالشغل الحقيقي بتاعك، وظبّط. والـ rightsizing والـ idle VM recommendations ببلاش وبيساعدوك في ده.
- قارن الأسعار، مش الـ specs بس. فيه machine types اتنين ممكن الاتنين ينفعوا، وسعرهم مختلف جدًا.
- الـ on-demand VMs هي الـ default. والـ Spot VMs أرخص من 60% لـ 91%، بس ممكن تتوقف أو تتمسح في أي وقت، فاستخدمها للشغل اللي ممكن يتقطع.
- الـ reservation بتضمنلك capacity في zone معينة، وبتدفع عليها سواء استخدمتها أو لأ.
- الـ sole-tenant node هو سيرفر حقيقي كامل للـ project بتاعك، عشان الـ licenses أو الـ compliance أو التحكم. وبتدفع على الـ node كله وفوقه 10%.
- الـ CUDs بتديك لحد 55% (و 70% للـ memory-optimized) مقابل التزام لسنة أو 3 سنين. والـ SUDs أوتوماتيك، لحد 20% أو 30%، بس على شوية series قديمة بس.
- الـ VM Manager بيهتم بالـ OS inventory والـ patching والـ OS policies على VMs كتير، عن طريق الـ OS Config agent.

## اختبر نفسك

1. على Compute Engine، مين المسؤول عن الـ patching بتاع الـ OS اللي جوه الـ VM بتاعتك؟
2. إيه الفرق بين الـ machine family والـ machine series والـ machine type؟
3. الـ `n2-highmem-8` فيها كام vCPU وقد إيه memory تقريبًا؟
4. التطبيق بتاعك شايل database كبيرة في الـ memory. هتبص على أنهي family الأول؟
5. عملت VM ومش متأكد إن حجمها صح. تعمل إيه؟
6. الـ idle VM recommendations بتبص على إيه، وعلى مدة قد إيه by default؟
7. فيه job بتشتغل كل ليلة بتعالج صور على دفعات، وتقدر تكمل من مكان ما وقفت. أنهي provisioning model يناسبها، وليه؟
8. إيه اللي بيحصل للـ Spot VM لما الـ Compute Engine يحتاج الـ capacity بتاعتها؟
9. عندك reservation لـ 4 VMs، بس اتنين بس اللي شغالين. بتدفع على إيه؟
10. قول سببين يخلوك تستخدم sole-tenant node.
11. الـ project بتاعك فيه VMs من نوع C3 و E2 بس، شغالين الشهر كله. هتاخد sustained use discounts؟
12. عندك 80 VM ومحتاج تطبّق security patch على الـ Linux VMs اللي في الـ production. هتستخدم إيه؟

<details>
<summary>الإجابات</summary>

1. انت. الـ Google بتدير الـ hardware والـ host OS والـ hypervisor، أما الـ guest OS وكل اللي عليه فبتوعك.
2. الـ family هي مجموعة machines لنوع معين من الشغل، زي general-purpose. والـ series هي جيل وتركيز معين جوه الـ family، زي N2. والـ machine type هو حجم ثابت جوه الـ series، زي `n2-standard-4`.
3. فيها 8 vCPUs، ولأنها `highmem` فيها حوالي 8 GB لكل vCPU، يعني 64 GB memory.
4. الـ Memory-optimized، لأنها بتديك memory أكتر بكتير لكل vCPU.
5. جرّبها بالشغل الحقيقي بتاعك وبـ load tests، وراقبها، وغيّر الـ machine type لو محتاج. وبعد شوية، بص على الـ machine type recommendations بتاعتها، اللي بتستخدم داتا الـ CPU والـ memory بتاعة آخر 8 أيام.
6. بتبص على استخدام الـ CPU والـ network، في 14 يوم by default.
7. الـ Spot VMs. لأن الـ job ممكن تتقطع وتكمل تاني، والـ Spot أرخص من 60% لـ 91%.
8. بتاخد تحذير قصير، وبعدين الـ Compute Engine بيوقفها (وده الـ default) أو بيمسحها، على حسب الـ termination action بتاعتها.
9. على الأربعة. بتدفع على كل اللي الـ reservation حاجزاه، بسعر الـ on-demand، لحد ما تمسح الـ reservation.
10. أي اتنين من دول: software الـ license بتاعه بالـ core أو بالـ CPU (يعني BYOL)، أو قوانين compliance بتطلب فصل فعلي في الـ hardware، أو التحكم في أنهي VMs تتشارك السيرفر وهو بيتعامل إزاي مع الـ maintenance.
11. لأ. الـ SUDs بتتطبق على N1 و N2 و N2D و C2 و M1 و M2 بس. ولـ C3 و E2، بص على الـ committed use discounts.
12. الـ Patch بتاع VM Manager، وتختار الـ VMs بالـ label (زي `env=prod`) وبالـ OS. والـ OS inventory management بيوريك أصلًا أنهي VMs ناقصها الـ patch.

</details>

## الجاي

الجزء الجاي هو [EP-07، عن الـ disks والـ OS images والـ instance groups في Compute Engine](../EP-07-Compute-Engine-Disks-OS-Images-and-Instance-Groups/README.ar.md).

---

<sub>روابط مفيدة: [دليل الـ machine families](https://docs.cloud.google.com/compute/docs/machine-resource) · [الـ Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot) · [الـ Reservations](https://docs.cloud.google.com/compute/docs/instances/reservations-overview) · [الـ Future reservations](https://docs.cloud.google.com/compute/docs/instances/future-reservations-overview) · [الـ Sole-tenant nodes](https://docs.cloud.google.com/compute/docs/nodes/sole-tenant-nodes) · [الـ Committed use discounts](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview) · [الـ Sustained use discounts](https://docs.cloud.google.com/compute/docs/sustained-use-discounts) · [الـ Machine type recommendations](https://docs.cloud.google.com/compute/docs/instances/apply-machine-type-recommendations-for-instances) · [الـ Idle VM recommendations](https://docs.cloud.google.com/compute/docs/instances/idle-vm-recommendations-overview) · [الـ VM Manager](https://docs.cloud.google.com/compute/vm-manager/docs/overview) · [أسعار الـ VMs](https://cloud.google.com/compute/vm-instance-pricing)</sub>

</div>
