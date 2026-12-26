[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · **Български** · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Плъзгач за усилие на размисъл DSH (стил Codex, самостоятелен)

Добавя плъзгач за усилие на размисъл в стил Codex в менюто с модели на DeepSeek Harness. Цветовете, звездният прах и преглежданото ниво следват копчето при влачене, а при пускане се прилага само показаното ниво. С десен бутон се настройват теми, частици и усещане за влачене. Това хранилище съдържа самостоятелното отделяне от dsh-think-speed.

## Основни функции

- Позиция, цветове, частици и ниво на преглед се обновяват заедно при влачене; потвърждение едва при пускане, с отмяна при прекъснат жест
- При избран Auto влаченето е само декоративно и никога не презаписва Auto на модела; изборът на конкретно ниво възстановява ръчното управление
- 4 усещания за влачене (бързо/чисто/пълно/меко щракване), 3-цветни градиенти, 4 форми на частици и 4 наслагващи се ефекта
- Достъпно с клавиатура (стрелки, Home/End); настройките с десен бутон действат мигновено и се съхраняват в текущия клиент

## Бърз старт

DSH Desktop: Настройки → Плъгини → Добави плъгин, въведете `dsh-codex-effort-slider`, след това напълно затворете и отворете DSH отново.
Windows ZIP: распаковайте ZIP от изданието в постоянна папка, изпълнете `install.cmd` и отворете DSH отново.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; тестове: `npm test` (Node 22+).
Щракнете с десен бутон върху плъзгача за настройки; на сенсорен екран дълго натискане или Shift+F10 с фокус върху клавиатурата също работи.

## Системни изисквания

DeepSeek Harness (Desktop или друг профил) с модел, поддържащ усилия на размисъл; Node.js 22+ за разработка.

## Бележки

- След инсталация напълно затворете и отворете DSH отново; плъзгачът се появява при моделите с поддръжка на усилие на размисъл.
- Това хранилище е fork / самостоятелно отделяне на Microqian2th/dsh-codex-effort-slider (MIT).

## Лиценз и признание

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider също е MIT, вижте CONTRIBUTORS.md.

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](README.md)

