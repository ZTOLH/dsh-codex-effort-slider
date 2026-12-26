[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · **ភាសាខ្មែរ** · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# ប៊ូតុងរុញកម្រិតគិតរបស់ DSH (ទម្រង់ Codex ដាច់ដោយឡែក)

បន្ថែមប៊ូតុងរុញកម្រិតគិតទម្រង់ Codex ទៅម៉ឺនុយម៉ូដែលរបស់ DeepSeek Harness។ ពេលអូស ពណ៌ ធូលីផ្កាយ និងកម្រិតមើលជាមុនដើរតាមប៊ូតុង ហើយពេលដោះដៃ មានតែកម្រិតដែលបង្ហាញប៉ុណ្ណោះដែលត្រូវបានអនុវត្ត។ ចុចកណ្ដុរស្ដាំដើម្បីកែសម្រួលស្បែក ភាគល្អិត និងអារម្មណ៍អូស។ ឃ្លាំងនេះជាផ្នែកដាច់ដោយឡែកពី dsh-think-speed។

## មុខងារសំខាន់ៗ

- ទីតាំង ពណ៌ ភាគល្អិត និងកម្រិតមើលជាមុនធ្វើបច្ចុប្បន្នភាពជាមួយគ្នាពេលអូស; បញ្ជាក់តែពេលដោះដៃ ហើយត្រឡប់វិញបើចលនាត្រូវបានលុបចោល
- ពេលជ្រើស Auto ការអូសគ្រាន់តែជាការតុបតែង ហើយមិនដែលជំនួស Auto របស់ម៉ូដែលទេ។ ការជ្រើសកម្រិតជាក់លាក់ ស្ដារការគ្រប់គ្រងដោយដៃវិញ
- អារម្មណ៍អូស ៤ មុខ (លឿន/ស្អាត/ពេញ/ចុចទន់), ពណ៌ប្រែប្រួល ៣ ពណ៌, ទម្រង់ភាគល្អិត ៤ មុខ និងឥទ្ធិពលដាក់ជាន់គ្នា ៤ មុខ
- ប្រើបានដោយក្ដារចុច (ព្រួញ, Home/End); ការកំណត់ចុចកណ្ដុរស្ដាំមានប្រសិទ្ធភាពភ្លាមៗ ហើយរក្សាទុកក្នុង client បច្ចុប្បន្ន

## ចាប់ផ្តើមរហ័ស

DSH Desktop: Settings → Plugins → Add Plugin បញ្ចូល `dsh-codex-effort-slider` រួចបិទ DSH ទាំងស្រុង ហើយបើកវិញ។
Windows ZIP: ពន្សាយ ZIP ពីការចេញផ្សាយទៅថតអចិន្ត្រៃយ៍ ដំណើរការ `install.cmd` រួចបើក DSH វិញ។
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; សាកល្បង: `npm test` (Node 22+)។
ចុចកណ្ដុរស្ដាំលើប៊ូតុងរុញដើម្បីកំណត់។ លើអេក្រង់ប៉ះ ការចុចជាប់យូរ ឬ Shift+F10 ពេលក្ដារចុចមានអារម្មណ៍ ក៏ដំណើរការដែរ។

## តម្រូវការប្រព័ន្ធ

DeepSeek Harness (Desktop ឬ profile ផ្សេង) ជាមួយម៉ូដែលដែលគាំទ្រកម្រិតគិត; Node.js 22+ សម្រាប់អភិវឌ្ឍន៍។

## កំណត់ចំណាំ

- បន្ទាប់ពីដំឡើង សូមបិទ DSH ទាំងស្រុង ហើយបើកវិញ។ ប៊ូតុងរុញនឹងលេចឡើងក្រោមម៉ូដែលដែលគាំទ្រកម្រិតគិត។
- ឃ្លាំងនេះជា fork / ផ្នែកដាច់ដោយឡែករបស់ Microqian2th/dsh-codex-effort-slider (MIT)។

## អាជ្ញាប័ណ្ណ និងការទទួលស្គាល់

[MIT](LICENSE)។ upstream Microqian2th/dsh-codex-effort-slider ក៏ជា MIT ដែរ មើល CONTRIBUTORS.md។

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](README.md)

