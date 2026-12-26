[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); اپ اسٹریم Microqian2th/dsh-codex-effort-slider بھی MIT ہے، دیکھیں CONTRIBUTORS.md۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](../../../README.md)

