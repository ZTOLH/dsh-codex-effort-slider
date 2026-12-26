[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · **فارسی (ایران)** · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (نسخه مستقل به سبک Codex)

لغزنده reasoning effort به سبک Codex را به فهرست مدل‌های DeepSeek Harness می‌افزاید. هنگام کشیدن، رنگ‌ها، غبار ستاره‌ای و سطح پیش‌نمایش دستگیره را دنبال می‌کنند و تنها سطح نمایش‌داده‌شده هنگام رها کردن اعمال می‌شود. برای پوسته، ذرات و حس کشیدن راست‌کلیک کنید. این مخزن بخش مستقل جدا شده از dsh-think-speed است.

## ویژگی‌های اصلی

- موقعیت، رنگ، ذرات و سطح پیش‌نمایش هنگام کشیدن هم‌زمان به‌روز می‌شوند؛ تنها هنگام رها کردن تأیید، و در صورت لغو ژست بازگشت
- هنگام انتخاب Auto، کشیدن تنها تزئینی است و هرگز Auto ارائه‌شده توسط مدل را بازنویسی نمی‌کند؛ انتخاب سطح مشخص کنترل دستی را بازمی‌گرداند
- 4 حس کشیدن (fast/clean/full/smooth snap)، گرادیان سه‌رنگ، 4 شکل ذره و 4 اثر قابل انباشتن
- دسترس‌پذیر با صفحه‌کلید (کلیدهای جهت، Home/End)؛ تنظیمات راست‌کلیک فوراً اعمال و در کارخواه جاری ذخیره می‌شود

## شروع سریع

DSH Desktop: Settings → Plugins → Add Plugin، عبارت `dsh-codex-effort-slider` را وارد کنید، سپس DSH را کاملاً بسته و مجدداً باز نمایید.
Windows ZIP: فایل ZIP انتشار را در پوشه دائمی استخراج، `install.cmd` را اجرا و DSH را باز کنید.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`؛ آزمون‌ها: `npm test` (Node 22+).
برای تنظیمات روی لغزنده راست‌کلیک کنید؛ فشار طولانی در لمس یا Shift+F10 با تمرکز صفحه‌کلید نیز کار می‌کند.

## نیازمندی‌های سیستم

DeepSeek Harness (Desktop یا نمایه دیگر) با مدل پشتیبان reasoning efforts؛ Node.js 22+ برای توسعه.

## نکات

- پس از نصب DSH را کاملاً بسته و مجدداً باز کنید؛ لغزنده زیر مدل‌های پشتیبان reasoning effort نمایان می‌شود.
- این مخزن انشعاب / جداسازی مستقل Microqian2th/dsh-codex-effort-slider (MIT) است.

## مجوز و مشارکت‌کنندگان

[MIT](LICENSE); بالادست Microqian2th/dsh-codex-effort-slider نیز MIT است، رجوع کنید به CONTRIBUTORS.md.

---

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](README.md)

