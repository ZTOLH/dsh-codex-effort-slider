[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); بالادست Microqian2th/dsh-codex-effort-slider نیز MIT است، رجوع کنید به CONTRIBUTORS.md.

---

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](../../../README.md)

