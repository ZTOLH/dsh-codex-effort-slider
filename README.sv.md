[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · **Svenska** · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reglage för resoneringsnivå (Codex-stil, fristående)

Lägger till ett reglage för resoneringsnivå i Codex-stil i DeepSeek Harness modellmeny. Färger, stjärndamm och förhandsvisad nivå följer knappen medan du drar, och vid släpp tillämpas endast den visade nivån. Högerklicka för att anpassa teman, partiklar och dragkänsla. Detta repo innehåller den fristående uppdelningen från dsh-think-speed.

## Huvudfunktioner

- Position, färger, partiklar och förhandsnivå uppdateras tillsammans under dragning; bekräftas först vid släpp, med återställning om gesten avbryts
- När Auto är valt är dragning endast dekorativ och åsidosätter aldrig modellens Auto; att välja en konkret nivå återställer manuell styrning
- 4 dragkänslor (snabb/ren/full/mjuk snap), 3-färgsgradienter, 4 partikelformer och 4 kombinerbara effekter
- Tangentbordsåtkomst (pilar, Home/End); högerklicksinställningar gäller direkt och sparas i aktuell klient

## Snabbstart

DSH Desktop: Inställningar → Plugins → Lägg till plugin, ange `dsh-codex-effort-slider`, avsluta sedan DSH helt och öppna igen.
Windows ZIP: packa upp release-ZIP i en permanent mapp, kör `install.cmd` och öppna DSH igen.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tester: `npm test` (Node 22+).
Högerklicka på reglaget för inställningar; på pekskärm fungerar långtryck eller Shift+F10 med tangentbordsfokus också.

## Systemkrav

DeepSeek Harness (Desktop eller annan profil) med en modell som stöder resoneringsnivåer; Node.js 22+ för utveckling.

## Anteckningar

- Avsluta DSH helt och öppna igen efter installation; reglaget visas under modeller som stöder resoneringsnivå.
- Detta repo är en fork / fristående uppdelning av Microqian2th/dsh-codex-effort-slider (MIT).

## Licens och erkännanden

[MIT](LICENSE); uppströms Microqian2th/dsh-codex-effort-slider är även MIT, se CONTRIBUTORS.md.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](README.md)

