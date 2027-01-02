# quran-app-data

ملفات بيانات تطبيق «الفرقان» التي يُنزّلها التطبيق عند الطلب. لا يوجد هنا كود.

## التفاسير (`tafsir/v1/`)

| الملف | الكتاب | المصدر | الرخصة |
|---|---|---|---|
| `muyassar.pack` | التفسير الميسّر، مجمع الملك فهد لطباعة المصحف الشريف | [QuranEnc.com](https://quranenc.com/ar/browse/arabic_moyassar)، الإصدار 1.0.1 (2026-11-09) | شروط QuranEnc.com: يُعاد نشره دون تعديل، مع ذكر المصدر ورقم الإصدار |
| `tabary.pack` | جامع البيان، ابن جرير الطبري | [مركز تفسير للدراسات القرآنية](https://tafsir.net)، عبر [tafsircenter/tafsir-mcp-data](https://huggingface.co/datasets/tafsircenter/tafsir-mcp-data) | CC BY 4.0 |
| `katheer.pack` | تفسير القرآن العظيم، ابن كثير | المصدر نفسه | CC BY 4.0 |
| `baghawy.pack` | معالم التنزيل، البغوي | المصدر نفسه | CC BY 4.0 |
| `saadi.pack` | تيسير الكريم الرحمن، عبد الرحمن السعدي | المصدر نفسه | CC BY 4.0 |

Attribution: Tafsir Center for Quranic Studies (https://tafsir.net), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

**ما الذي تغيّر في التفاسير الأربعة من مركز تفسير:** حُذفت حواشي المحقق (فروق المخطوطات، ومواضع الروايات، والإحالات)، وبقيت الحواشي التي فيها حكم على الإسناد منفصلة عن النص. وحُذفت المعقوفات التي تشرحها حاشية محذوفة مع بقاء كلماتها، وحُذفت وسوم HTML. لم تتغير كلمة من كلام المؤلفين. أما التفسير الميسّر فمنقول دون أي تعديل.

تُبنى الملفات بالأداة `05_tools/build_tafsir_packs.mjs` في مستودع التطبيق.

**صيغة الملف:** `FTAF1\n`، ثم طول الفهرس (u32 little endian)، ثم فهرس JSON فيه موضع كل سورة وطولها، ثم JSON مضغوط بـ gzip لكل سورة: `[[النص, [الحواشي]], ...]` لكل آية.

## كتب السنة (`sunnah/v1/`)

| الملف | الكتاب | الطبعة | الأحاديث |
|---|---|---|---|
| `muslim.pack` | صحيح مسلم، الإمام مسلم بن الحجاج | دار إحياء التراث العربي، ترقيم محمد فؤاد عبد الباقي | ٣٠٣٣ (الرقم ١٨٢٤ غير موجود في الملف المصدر) |
| `ahmad.pack` | مسند الإمام أحمد بن حنبل | مؤسسة الرسالة | ٢٧٦٤٧ |

في كل ملف طبقتان منفصلتان، لكل منهما مصدرها ورخصتها:

| الطبقة | المصدر | الرخصة |
|---|---|---|
| النص والأبواب والأرقام | مدوّنة [OpenITI](https://openiti.org)، [إصدار Zenodo رقم 17767721](https://zenodo.org/records/17767721)، من نصوص المكتبة الشاملة | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): ذكر المصدر، وعدم الاستخدام التجاري، والمشاركة بالرخصة نفسها |
| التشكيل | [Open-Hadith-Data](https://github.com/mhashim6/Open-Hadith-Data)، وأصل ملفاته برنامج Islam Ware (2006–2014) | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) للقاعدة و[DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) لمحتواها، كما يعلن المشروع |

Attribution: hadith texts from the OpenITI corpus (https://openiti.org), licensed under CC BY-NC-SA 4.0; this adapted text is shared under the same licence, for non-commercial use only. The vowel layer contains information from Open-Hadith-Data, made available under the Open Database License (ODbL) 1.0, and this derived layer is offered under the ODbL 1.0 too.

**ما الذي تغيّر:** حُذفت علامات الصفحات وتعليقات المحقق المعاصر، وصُحّح موضع أرقام قليلة، ولم تُغيَّر كلمة. ونُقل التشكيل إلى الكلمة المطابقة في موضعها فقط، وما عداها بقي دون تشكيل. ولا تُذكر درجات أحاديث المسند. ولم تُراجع الملفات بعد من أهل العلم.

إن كنت صاحب حق في شيء من هذه الملفات فافتح Issue في هذا المستودع لنصححه أو نحذفه.

تُبنى الملفات بالأداة `05_tools/build_sunnah_books.mjs` في مستودع التطبيق، وتبدأ بـ `FSUN1\n`.

## الفتاوى (`fatwa/v1/`)

| الملف | المفتي | المصدر | الفتاوى |
|---|---|---|---|
| `binbaz.pack` | الشيخ عبد العزيز بن عبد الله بن باز رحمه الله | [الموقع الرسمي للشيخ ابن باز](https://binbaz.org.sa)، سُحبت من 2026-12-30 إلى 2027-01-02 | ١٩٦٥٠ |

- **شروط النقل:** حقوق الفتاوى لأصحابها. وتذييل الموقع يتيح النقل لكل مسلم بشرط ذكر المصدر، وأذنت مؤسسة الشيخ بالنقل بشرط ذكر المصدر، وألا يُغيَّر النص، وألا يُقتطع منه ما يغيّر الفتوى أو الحكم. ومن نقل من هذا الملف فعليه الشروط نفسها.
- **ما الذي تغيّر:** كل فتوى كاملة بسؤالها وجوابها وحواشيها، ومعها رقمها في الموقع ليُفتح أصلها. وقورنت كلها بصفحاتها حرفًا حرفًا. كُتبت رموز خط الموقع (مثل ﷺ و«رضي الله عنه») حروفًا، وحُذفت كلمة «السؤال:» أو «س:» من أول السؤال.
- **ما ليس فيه:** الملف ليس كل فتاوى الشيخ. لم تدخل فيه مسائل الطلاق والتكفير والجهاد والعقوبات ونحوها، لأن جوابها يحتاج إلى معرفة حال السائل. وتقسيم الأبواب من عمل التطبيق.

قد تختص الفتوى بحال السائل، فلا تُعمَّم على كل حال.

إن كنت صاحب حق في شيء من هذه الملفات فافتح Issue في هذا المستودع لنصححه أو نحذفه.

تُبنى الملفات بالأداة `tool/build_fatwa_pack.dart` في مستودع التطبيق.

## خلفيات الآيات والأحاديث (`media_cards/v1/`)

صور ومقاطع يكتب التطبيق فوقها آية أو حديثًا للمشاركة. مصدرها [Pexels](https://www.pexels.com)، [برخصة Pexels](https://www.pexels.com/license/)، وليست ملكًا لهذا المستودع. وُضعت هنا ليستعملها التطبيق فقط: لا تُبَع ولا يُعَد توزيعها مستقلة، ومن أراد صورة أو مقطعًا منها فليأخذه من Pexels.

- **ما الذي تغيّر:** قُصّت الصور إلى 1080×1920، والمقاطع إلى 8 ثوانٍ على الأكثر بمقاس 720×1280، وحُذف صوتها.
- **الصور (46)**، المصوّر ثم رقم الصورة: 244411608 (12361274)، 75711057 (10259424)، adrien-olichon-1257089 (12067501)، alexisricardoalaurin (12963517)، basiciggy (9567594)، bica_52-3449362 (15244954)، brett-sayles (3638046)، christina99999 (34363588)، cloud-sailor-studios-256416413 (12578398)، dajana-reci-289671698 (13860066)، dhruv-sharma-2148166914 (40426290)، eberhardgross (1366909)، eberhardgross (8389250)، enginakyurt (29147670)، faheem-ahamad-422934800 (16733037)، fatih-uslu-3054970 (29568254)، hee-kwang-lee-493470116 (16661298)، isaac-mitchell-278678383 (13771600)، joostvanos (30876675)، kevin-grey-807857003 (19206459)، maria-charizani-3542905 (6128843)، mike-abrantes-3663933 (6034629)، milivigerova (11946212)، mlkbnl (31128376)، mostafa-ft-shots-98391 (10895651)، muhammad-abdullah-2002371 (12662176)، natural-light-visuals-2159166246 (39996074)، nourzantem (34506342)، nuh-kostekli-3374593 (10974788)، pikeriel (12627581)، raouf-bedrani-190703936 (11377054)، raouf-bedrani-190703936 (11377055)، rebornfilmes (18874518)، rickyesquivel (3027854)، seliz-ergin-gizep-2156251119 (39281443)، serinus (41804834)، shivm96 (17288670)، shyam-mishra-203327 (13922023)، stijn-dijkstra-1306815 (18709783)، stuffedbox-ng-513424808 (16237513)، tamara-g-p-2157458231 (38322889)، taryn-elliott (4405243)، thepataskar (34234384)، to-fu-323519936 (14821006)، vinicius-quaresma-511530024 (33057232)، yusuf-kaya-288172498 (19001090).
- **المقاطع (56)**، اسم الملف، ومعه رقم صفحته في Pexels إن اختلف: [4536559](https://www.pexels.com/video/4536559/)، [7379774](https://www.pexels.com/video/7379774/)، [8433742](https://www.pexels.com/video/8433742/)، [8745471](https://www.pexels.com/video/8745471/)، [9908019](https://www.pexels.com/video/9908019/)، [10395606](https://www.pexels.com/video/10395606/)، [10544765](https://www.pexels.com/video/10544765/)، [11276427](https://www.pexels.com/video/11276427/)، [11426171](https://www.pexels.com/video/11426171/)، [11897264](https://www.pexels.com/video/11897264/)، [11903128](https://www.pexels.com/video/11903128/)، 12074899 ([27109544](https://www.pexels.com/video/27109544/))، 12138778 ([27413964](https://www.pexels.com/video/27413964/))، [12193285](https://www.pexels.com/video/12193285/)، 12350815 ([28286015](https://www.pexels.com/video/28286015/))، 12422013 ([28566877](https://www.pexels.com/video/28566877/))، [12476172](https://www.pexels.com/video/12476172/)، 12493637 ([28845333](https://www.pexels.com/video/28845333/))، [12522218](https://www.pexels.com/video/12522218/)، 12556574 ([29045880](https://www.pexels.com/video/29045880/))، 12804254 ([29803977](https://www.pexels.com/video/29803977/))، 12827608 ([29877763](https://www.pexels.com/video/29877763/))، 12908063 ([30098016](https://www.pexels.com/video/30098016/))، 13088713 ([30561042](https://www.pexels.com/video/30561042/))، 13665849 ([32061495](https://www.pexels.com/video/32061495/))، 13927155 ([32666158](https://www.pexels.com/video/32666158/))، 14495120 ([34198277](https://www.pexels.com/video/34198277/))، 14499649 (لم نجد رقم صفحته)، 14893068 ([35155761](https://www.pexels.com/video/35155761/))، 14908284 ([35189259](https://www.pexels.com/video/35189259/))، 14949413 ([35287186](https://www.pexels.com/video/35287186/))، 14985468 ([35368099](https://www.pexels.com/video/35368099/))، 15002289 ([35407650](https://www.pexels.com/video/35407650/))، 15017834 ([35447276](https://www.pexels.com/video/35447276/))، 15190669 ([35825483](https://www.pexels.com/video/35825483/))، 15215441 ([35876549](https://www.pexels.com/video/35876549/))، 15245193 ([35940331](https://www.pexels.com/video/35940331/))، 15396430 ([36305433](https://www.pexels.com/video/36305433/))، 15464728 ([36470103](https://www.pexels.com/video/36470103/))، 15634329 ([36906465](https://www.pexels.com/video/36906465/))، 15916485 ([37528384](https://www.pexels.com/video/37528384/))، 16200275 ([38157601](https://www.pexels.com/video/38157601/))، 16397889 ([38609720](https://www.pexels.com/video/38609720/))، 16499911 ([38817504](https://www.pexels.com/video/38817504/))، 16614420 ([39044221](https://www.pexels.com/video/39044221/))، 17044173 ([39944608](https://www.pexels.com/video/39944608/))، 17243437 ([40360817](https://www.pexels.com/video/40360817/))، 17283797 ([40446367](https://www.pexels.com/video/40446367/))، 17287947 ([40458426](https://www.pexels.com/video/40458426/))، [17416258](https://www.pexels.com/video/17416258/)، [17469567](https://www.pexels.com/video/17469567/)، 17874345 ([41720704](https://www.pexels.com/video/41720704/))، 17954954 ([41909378](https://www.pexels.com/video/41909378/))، [18953366](https://www.pexels.com/video/18953366/)، [20302274](https://www.pexels.com/video/20302274/)، [20414184](https://www.pexels.com/video/20414184/).
- **مقاطع بأسماء ملفات المشروع (8):** Quds01، Quds03، View06، View01، View02، View04، View05، View07.

Photos and videos provided by [Pexels](https://www.pexels.com) under the [Pexels License](https://www.pexels.com/license/), cropped and re-encoded for use inside the app only.

`catalog.json` قائمة الملفات بأحجامها وبصمات SHA-256، و`version.txt` رقم إصدارها. تبنيهما الأداة `05_tools/build_media_catalog.ps1` في مستودع التطبيق.

إن كنت صاحب حق في شيء من هذه الملفات فافتح Issue في هذا المستودع لنحذفه.
