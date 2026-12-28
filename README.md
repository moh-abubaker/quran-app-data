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
