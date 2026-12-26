[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **Русский** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Ползунок уровня рассуждений DSH (отдельная версия в стиле Codex)

Добавляет ползунок уровня рассуждений в стиле Codex в меню моделей DeepSeek Harness. При перетаскивании цвет, звёздная пыль и предварительный уровень меняются вместе, а применяется только уровень, видимый при отпускании. ПКМ открывает настройки тем, частиц и ощущения перетаскивания. Отдельная версия, выделенная из dsh-think-speed.

## Ключевые возможности

- Позиция, цвет, частицы и preview-уровень синхронизируются при перетаскивании; фиксация только при отпускании, откат при отмене жеста
- В режиме Auto перетаскивание только декоративно и не перекрывает Auto от модели; выбор конкретного уровня возвращает ручное управление
- 4 режима перетаскивания, 3-цветные градиенты, 4 формы частиц и 4 накапливаемых эффекта
- Доступ с клавиатуры (стрелки, Home/End); настройки по ПКМ применяются сразу и сохраняются в клиенте

## Быстрый старт

DSH Desktop: Настройки → Плагины → Добавить плагин, введите `dsh-codex-effort-slider`, полностью закройте и откройте DSH.
Windows ZIP: распакуйте ZIP в постоянную папку, запустите `install.cmd` и перезапустите DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; тесты `npm test` (Node 22+).
ПКМ по ползунку открывает настройки; на тач-экране — долгое нажатие, с клавиатуры — Shift+F10.

## Требования

DeepSeek Harness с моделью, поддерживающей уровни рассуждений; Node.js 22+ для разработки.

## Примечания

- После установки полностью перезапустите DSH; ползунок появится в меню поддерживаемых моделей.
- Репозиторий является форком / отдельной версией Microqian2th/dsh-codex-effort-slider (MIT).

## Лицензия и авторство

[MIT](LICENSE); апстрим Microqian2th/dsh-codex-effort-slider также MIT, авторы — CONTRIBUTORS.md.

---

Полные детали, скриншоты и технические заметки см. в [Полная документация на китайском](README.md)
