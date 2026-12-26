[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Українська** · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Повзунок рівня міркувань DSH (стиль Codex, окрема версія)

Додає повзунок рівня міркувань у стилі Codex до меню моделей DeepSeek Harness. Кольори, зоряний пил і попередній перегляд рівня рухаються разом із повзунком, а після відпускання застосовується лише показаний рівень. Клік правою кнопкою дозволяє налаштувати теми, частинки та відчуття перетягування. Цей репозиторій містить окреме відгалуження від dsh-think-speed.

## Ключові можливості

- Позиція, кольори, частинки та попередній рівень оновлюються разом під час перетягування; фіксація лише після відпускання зі скасуванням при перерваному жесті
- Коли вибрано Auto, перетягування лише декоративне й ніколи не перезаписує Auto від моделі; вибір конкретного рівня відновлює ручне керування
- 4 варіанти відчуття (швидкий/чистий/повний/м'який snap), 3-кольорові градієнти, 4 форми частинок і 4 сумісні ефекти
- Доступність із клавіатури (стрілки, Home/End); налаштування правою кнопкою діють миттєво й зберігаються в поточному клієнті

## Швидкий старт

DSH Desktop: Налаштування → Плаґіни → Додати плаґін, введіть `dsh-codex-effort-slider`, потім повністю закрийте й відкрийте DSH знову.
Windows ZIP: розпакуйте ZIP із релізу в постійну теку, запустіть `install.cmd`, а потім відкрийте DSH знову.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; тести: `npm test` (Node 22+).
Клікніть правою кнопкою по повзунку для налаштувань; на сенсорному екрані довге натискання або Shift+F10 при фокусі клавіатури також працює.

## Системні вимоги

DeepSeek Harness (Desktop або інший профіль) із моделлю, що підтримує рівні міркувань; Node.js 22+ для розробки.

## Примітки

- Після встановлення повністю закрийте й відкрийте DSH знову; повзунок з'явиться в моделях із підтримкою рівня міркувань.
- Цей репозиторій є форком / окремим відгалуженням Microqian2th/dsh-codex-effort-slider (MIT).

## Ліцензія та авторство

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider також MIT, див. CONTRIBUTORS.md.

---

Усі деталі, скріншоти та технічні примітки див. у [Повна документація китайською](README.md)

