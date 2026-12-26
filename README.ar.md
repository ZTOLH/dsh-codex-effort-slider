[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · **مصرى** · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (نسخة مستقلة بأسلوب Codex)

يضيف منزلق reasoning effort بأسلوب Codex إلى قائمة نماذج DeepSeek Harness. أثناء السحب تتبع الألوان وغبار النجوم ومستوى المعاينة المقبض، ولا يُطبَّق عند الإفلات إلا المستوى المعروض. انقر بالزر الأيمن لتخصيص الثيمات والجزيئات وإحساس السحب. هذا المستودع هو الجزء المستقل المنفصل عن dsh-think-speed.

## المميزات الرئيسية

- الموضع والألوان والجزيئات ومستوى المعاينة تتحدث معاً أثناء السحب؛ الالتزام عند الإفلات فقط، مع تراجع عند إلغاء الإيماءة
- عند اختيار Auto يكون السحب زخرفياً فقط ولا يتجاوز Auto الذي يوفره النموذج؛ اختيار مستوى محدد يعيد التحكم اليدوي
- 4 أنماط سحب (fast/clean/full/smooth snap)، تدرجات ثلاثية الألوان، 4 أشكال جزيئات و4 تأثيرات قابلة للتراكم
- متاح بلوحة المفاتيح (الأسهم، Home/End)؛ إعدادات النقر الأيمن تُطبَّق فوراً وتُحفظ في العميل الحالي

## البدء السريع

DSH Desktop: Settings → Plugins → Add Plugin، أدخل `dsh-codex-effort-slider`، ثم أغلق DSH تماماً وأعد فتحه.
Windows ZIP: فكّ ZIP الإصدار في مجلد دائم، شغّل `install.cmd`، ثم أعد فتح DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`؛ الاختبارات: `npm test` (Node 22+).
انقر بالزر الأيمن على المنزلق للإعدادات؛ الضغط المطوّل على اللمس أو Shift+F10 مع تركيز لوحة المفاتيح يعمل أيضاً.

## متطلبات النظام

DeepSeek Harness (Desktop أو ملف تعريف آخر) مع نموذج يدعم reasoning efforts؛ Node.js 22+ للتطوير.

## ملاحظات

- أغلق DSH تماماً وأعد فتحه بعد التثبيت؛ يظهر المنزلق تحت النماذج التي تدعم reasoning effort.
- هذا المستودع تفريع / فصل مستقل من Microqian2th/dsh-codex-effort-slider (MIT).

## الترخيص والحقوق

[MIT](LICENSE); المصدر Microqian2th/dsh-codex-effort-slider MIT أيضاً، راجع CONTRIBUTORS.md.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](README.md)

