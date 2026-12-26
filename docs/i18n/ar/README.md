[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); المصدر Microqian2th/dsh-codex-effort-slider MIT أيضاً، راجع CONTRIBUTORS.md.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](../../../README.md)

