# خريطة لوحة تحكم Whats360

استخدم القائمة الجانبية للوصول للصفحات دي بعد تسجيل الدخول. المسارات مرجع للتنقّل داخل الواجهة، مش نقاط REST API. ظهور الشاشة أو النموذج مش دليل إن الخدمة مفعلة أو إن كل الإجراءات متاحة على حسابك.

| # | الشاشة | المسار | الاستخدام |
|---:|---|---|---|
| 1 | [لوحة التحكم](reference-inbox.md#section-01) | `/user` | الإحصاءات والروابط السريعة |
| 2 | [صندوق الوارد](reference-inbox.md#section-02) | `/user/inbox` | الردود والوسائط وأدوات المحادثة وCRM |
| 3 | [القوالب](reference-inbox.md#section-03) | `/user/templates` | قوالب الرسائل والعروض والردود المختصرة |
| 4 | [الحملات](reference-campaigns.md#section-04) | `/user/campaigns` | إعداد الحملات ومراجعة الجدولة والمستلمين والنتيجة |
| 5 | [إدارة المجموعات](reference-inbox.md#section-05) | `/user/groups` | عرض المجموعات والعضوية والأعضاء |
| 6 | [البوتات](reference-automation.md#section-06) | `/user/bots` | الردود بالكلمات المفتاحية وإعداد بوت AI |
| 7 | [قواعد المحادثات](reference-automation.md#section-07) | `/user/auto-rules` | نقل المحادثات بين الحالات حسب الحدث والشرط |
| 8 | [رد الغياب](reference-automation.md#section-08) | `/user/away-message` | رد آلي حسب جدول العمل والمنطقة الزمنية |
| 9 | [بوتات المحادثة](reference-automation.md#section-09) | `/user/conversation-bots` | الأسئلة المتسلسلة، جامع البيانات والنتائج |
| 10 | [Persona](reference-automation.md#section-10) | `/user/personas` | تعريف المساعد وأسلوبه وقواعده وربطه ببوت |
| 11 | [الموظفون](reference-automation.md#section-11) | `/user/staff` | الأجهزة والصلاحيات وساعات العمل وخطط التوزيع |
| 12 | [دليل الهاتف](reference-inbox.md#section-12) | `/user/phonebooks` | إدارة جهات الاتصال والقوائم والتصدير |
| 13 | [الملاحظات والمهام](reference-automation.md#section-13) | `/user/notes-tasks` | متابعة المحادثات بملاحظات ومهام |
| 14 | [لوحة CRM](reference-crm.md#section-14) | `/user/crm` | نظرة على سجلات العملاء والروابط السريعة |
| 15 | [إعدادات CRM](reference-crm.md#section-15) | `/user/crm-settings` | تعريف حالات المحادثة وأنواع العملاء |
| 16 | [التصنيفات](reference-crm.md#section-16) | `/user/tags` | إنشاء وسوم واستخدامها لتنظيم المحادثات |
| 17 | [خط الصفقات](reference-crm.md#section-17) | `/user/deals` | متابعة مراحل الصفقات |
| 18 | [العملاء](reference-crm.md#section-18) | `/user/customers` | فرز العملاء ومراجعة حالتهم وربطهم بالصفقات |
| 19 | [مركز الميديا](reference-inbox.md#section-19) | `/user/media-hub` | استعراض وسائط المحادثات وفلاترها |
| 20 | [المدفوعات](reference-crm.md#section-20) | `/user/customer-payments` | متابعة روابط الدفع والسجلات المتاحة |
| 21 | [تقييم رضا العملاء](reference-crm.md#section-21) | `/user/csat` | مراجعة التقييمات التي طُلبت من داخل المحادثة |
| 22 | [التقارير](reference-crm.md#section-22) | `/user/reports` | تصفية أداء الرسائل حسب الفترة والجهاز |
| 23 | [مصادر البيانات](reference-integrations.md#section-23) | `/user/smart-info` | عرض بيانات من نظامك بجانب المحادثة بعد الإعداد |
| 24 | [ربط المتجر](reference-integrations.md#section-24) | `/user/store-link` | ربط متجر مدعوم وربط حالات الطلب بأنواع العملاء، عند الإتاحة |
| 25 | [خدماتي](reference-account.md#section-25) | `/user/services` | عرض الخدمات المتاحة وإدارة الخدمة حسب الاشتراك |
| 26 | [الكول سنتر](reference-account.md#section-26) | `/user/callcenter` | المراقبة والسجلات والخطوط والوكلاء والجودة والتقارير بعد الإعداد |
| 27 | [الأجهزة](reference-inbox.md#section-27) | `/user/devices` | اختيار نوع القناة وإدارة اتصال الجهاز |
| 28 | [الويب هوك](reference-integrations.md#section-28) | `/user/webhooks` | اختيار أحداث ترسل إلى نظام خارجي وإعداد قوالب الربط |
| 29 | [HookURL](reference-integrations.md#section-29) | `/user/hookurl` | إعداد رابط استقبال خارجي مرتبط بجهاز |
| 30 | [تنشيط الأرقام](reference-campaigns.md#section-30) | `/user/warmer` | عرض إعدادات نشاط الجهاز؛ لا يضمن منع الحظر أو إتاحة الإرسال |
| 31 | [أدوات واتساب](reference-account.md#section-31) | `/user/whatsapp-extras` | مساعدات متاحة للجهاز المتصل، منها أدوات الوسائط والروابط |
| 32 | [المطورون](reference-integrations.md#section-32) | `/user/developers` | إدارة بيانات اعتماد الـAPI وقراءة أمثلة ومرجع الواجهة |
| 33 | [الاشتراك والفواتير](reference-account.md#section-33) | `/user/subscription` | مراجعة الباقة، الموارد، الاستخدام والفواتير |
| 34 | [الإحالات](reference-account.md#section-34) | `/user/referrals` | مراجعة الإحالات والشروط الحالية داخل الحساب |
| 35 | [الدعم الفني](reference-account.md#section-35) | `/user/tickets` | فتح تذكرة ومتابعتها بلا مشاركة أسرار أو بيانات غير لازمة |
| 36 | [سياسات واتساب](reference-campaigns.md#section-36) | `/user/wa-policies` | مراجعة إرشادات الاستخدام وحالة الأجهزة |
| 37 | [التحقق من رقم](reference-inbox.md#section-37) | `/user/verify-phone` | عرض أداة التحقق لجهاز متصل؛ استخدمها فقط ضمن غرض مشروع ومصرح به |
| 38 | [الإعدادات](reference-account.md#section-38) | `/user/settings` | الحساب، المظهر، إعدادات الأمان وظهور أدوات CRM |

راجع إعدادات الاشتراك قبل شحن الرصيد أو تفعيل خدمة برسوم. فصل الجهاز وحذفه، تجديد التوكن، الإرسال الفعلي، وتطبيق قواعد على كل المحادثات إجراءات تغير الحساب أو تؤثر على عملاء. ما تستخدمهاش لاختبار إن صفحة بتشتغل.
