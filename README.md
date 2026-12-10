# MAI app downloads

Installable Android builds of the MAI app.

| File | Version | What it has |
| --- | --- | --- |
| mai-app-preview-client-1.3.40-build47-arm64.apk | 1.3.40 build 47 | حسابات المهندسين: المكتب يعمل حساب دخول حقيقي لكل مهندس (إيميل وكود وكلمة سر)، ويوقف الدخول ويشغله ويعيد تعيين كلمة السر ويغير الكود، والمهندس يدخل بالكود أو الإيميل من باب المهندس والجهاز يفتكره لو طلب؛ صفحة المشاريع: كارت للمشاريع المكتملة 100% وكارت لقيد التنفيذ، وتحتهم آخر 3 مشاريع فتحها أي حد من سجل الحركة بالاسم والوقت؛ المهندس يشوف المشاريع المحددة له بس ومفيش حاجة لو مفيش ولا واحد محدد له؛ خطوة الفتحات: تكتب عرض وارتفاع كل باب وشباك بنفسك والمقاسات الجاهزة اختيار سريع بس، واللي تكتبه هو اللي بيتحسب في الكميات؛ كل حاجة من بيلد 45 |
| mai-app-preview-client-1.3.38-build45-arm64.apk | 1.3.38 build 45 | login asks who is signing in before anything else: عميل (the project code only, no password) or مهندس (the code the office gave him or his email, plus the password, with a remember-me switch); the choice is remembered on the device so a returning client lands on the code field; everything from build 44 |
| mai-app-preview-client-1.3.37-build44-arm64.apk | 1.3.37 build 44 | جدول خامات: every بند with its حصر quantity, its deliveries (quantity, date, supplier and price when filled) and its accuracy %, plus a per-material total for رمل، أسمنت، معجون، سيلر; المصنعيات tab: every labour بند with its value, its payments with dates, what is left, its progress, and one ledger of every movement on the contractors' accounts, newest first; everything from build 43 |
| mai-app-preview-client-1.3.36-build43-arm64.apk | 1.3.36 build 43 | audit log: who signed in, which tabs and reports were opened, and which reports were downloaded, each line with the person and the time, readable only by the owner (admins) in a screen of its own with a person and date filter, clients and engineers see nothing; screenshots and screen recording blocked on every screen; the audit collection and its rules ship with the two-step ruleset (firestore.step1.rules / firestore.rules) and 41 rules tests; everything from build 42 |
| mai-app-1.3.5-build12-arm64.apk | 1.3.5 build 12 | label/value rows stack on phone widths in الحصر and نظرة so nothing wraps a character per line; everything from build 11 |
| mai-app-1.3.6-build13-arm64.apk | 1.3.6 build 13 | all per-item الحصر prices editable in الأسعار; grout and clip type selectors in الحصر; everything from build 12 |
| mai-app-1.3.7-build14-arm64.apk | 1.3.7 build 14 | saves never overwrite a newer change made on the site or another phone: they merge per space or are refused naming the field; everything from build 13 |
| mai-app-1.3.9-build16-arm64.apk | 1.3.9 build 16 | التشطيبات والفرش: full item editing (name, contractor, cost, paid ledger, manual or حصر mode, dates, sub-details, delete); دفعات: client payments ledger; prices show shared vs local; everything from build 14 |
| mai-app-1.3.12-build19-arm64.apk | 1.3.12 build 19 | بيانات tab (project fields, office percentages, scheduled payments, engineer); حسابات تقريبية (preview, save, apply); prices read from the shared office document settings/hasrat and written per key when signed in; everything from build 16 |
| mai-app-1.3.16-build23-arm64.apk | 1.3.16 build 23 | طاقم: contractors with linked بنود, labor and a payment ledger that moves the linked بند; المهندسون: engineers, salary, bonuses, history, suspend/delete; حسابات and حساباتي as read-only summaries; اختيارات التأسيس as a native form with the client lock and unlock requests; everything from build 19 |
| mai-app-1.3.26-build33-arm64.apk | 1.3.26 build 33 | الصور and فواتير: pick a photo from the gallery or camera into a project (kept inside the project record while Firebase Storage is not enabled), invoice upload with a clear Arabic message when Storage is off; حسابات and المهندسون labels now in Arabic; تلقائي: fills the ten بنود from the حصر numbers (materials on the item cost, labor on the linked crew) and leaves hand-priced بنود alone; create a new project from the projects list; duplicate a project with fresh ids, payments and photos cleared; everything from build 23 |
| mai-app-1.3.27-build34-arm64.apk | 1.3.27 build 34 | الصور keeps the project document inside Firestore's 1 MiB limit: photos are shrunk first, a photo that would fill the project is refused with an Arabic message before anything is saved, and normal edits keep saving; everything from build 33 |
| mai-app-1.3.4-build11-arm64.apk | 1.3.4 build 11 | network fix: the release build now has INTERNET permission, so login actually reaches Firebase; logo launcher icon and logo on the login screen; everything from build 8 |
| mai-app-1.3.2-build8-arm64.apk | 1.3.2 build 8 | login by email or engineer username with his email pre-filled, create-account path, remembered device; projects, الحصر, المسطحات, اختيارات العميل, prices, four reports with print, PDF and WhatsApp |
| mai-app-1.3.1-build5-arm64.apk | 1.3.1 build 5 | login by email or engineer username, remembered device, password reset |
| mai-app-1.3.0-build4-arm64.apk | 1.3.0 build 4 | login (email only), four reports |
| mai-app-1.2.0-build3-arm64.apk | 1.2.0 build 3 | login (email only), prices, spaces report |
| mai-app-1.1.0-build2-arm64.apk | 1.1.0 build 2 | login, projects, الحصر, المسطحات, اختيارات العميل |
| mai-app-1.0.0-build1-arm64.apk | 1.0.0 build 1 | login, projects, الحصر only |

All are arm64 and install on any modern Android phone.
Build 2 and later share the same signing key, so they update over each other.
