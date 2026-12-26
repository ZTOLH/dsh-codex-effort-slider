[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · **اردو** · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex طرز آزاد ایڈیشن)

DeepSeek Harness ماڈل مینو میں Codex طرز کا reasoning effort سلائیڈر شامل کرتا ہے۔ گھسیٹتے وقت رنگ، ستاروں کی گرد اور پیش منظر کی سطح ناب کے ساتھ بدلتی ہیں، اور چھوڑنے پر صرف دکھائی گئی سطح لاگو ہوتی ہے۔ تھیم، ذرات اور گھسیٹنے کا احساس بدلنے کے لیے رائٹ کلک کریں۔ یہ ریپو dsh-think-speed سے الگ کیا گیا آزاد حصہ ہے۔

## اہم خصوصیات

- گھسیٹتے وقت پوزیشن، رنگ، ذرات اور پیش منظر کی سطح ایک ساتھ بدلتی ہیں؛ چھوڑنے پر ہی کمٹ، اور اشارہ منسوخ ہونے پر رول بیک
- Auto منتخب ہونے پر گھسیٹنا محض سجاٹی ہے اور ماڈل کے Auto کو کبھی اوور رائیڈ نہیں کرتا؛ مخصوص سطح منتخب کرنے پر دستی کنٹرول واپس آتا ہے
- 4 گھسیٹنے کے احساسات (fast/clean/full/smooth snap)، 3 رنگی گریڈینٹ، 4 ذرّے کی شکلیں اور 4 ایک ساتھ لاگو ہونے والے اثرات
- کی بورڈ قابلِ رسائی (تیر، Home/End)؛ رائٹ کلک ترتیبات فوراً لاگو ہوتی ہیں اور موجودہ کلائنٹ میں محفوظ رہتی ہیں

## فوری آغاز

DSH Desktop: Settings → Plugins → Add Plugin میں `dsh-codex-effort-slider` درج کریں، پھر DSH مکمل بند کر کے دوبارہ کھولیں۔
ونڈوز ZIP: ریلیز ZIP کو مستقل فولڈر میں نکالیں، `install.cmd` چلائیں، پھر DSH کھولیں۔
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; جانچ: `npm test` (Node 22+)۔
ترتیبات کے لیے سلائیڈر پر رائٹ کلک؛ ٹچ پر لمبا دبانا یا کی بورڈ فوکس میں Shift+F10 بھی کام کرتا ہے۔

## سسٹم کی ضروریات

reasoning efforts کی حمایت کرنے والے ماڈل کے ساتھ DeepSeek Harness (Desktop یا دوسرا پروفائل)؛ ترقی کے لیے Node.js 22+۔

## نوٹس

- انسٹال کے بعد DSH مکمل بند کر کے دوبارہ کھولیں؛ سلائیڈر reasoning effort والے ماڈلز کے نیچے نظر آتا ہے۔
- یہ ریپو Microqian2th/dsh-codex-effort-slider (MIT) کا فورک / آزاد تقسیم ہے۔

## لائسنس اور سہرا

[MIT](LICENSE); اپ اسٹریم Microqian2th/dsh-codex-effort-slider بھی MIT ہے، دیکھیں CONTRIBUTORS.md۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](README.md)

