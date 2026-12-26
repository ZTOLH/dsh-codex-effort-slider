[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · **Dansk** · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Skyder for ræsonneringsindsats (Codex-stil, selvstændig)

Tilføjer en Codex-stil skyder for ræsonneringsindsats til DeepSeek Harness' modelmenu. Farver, stjernestøv og forhåndsviset niveau følger knappen under træk, og ved slip anvendes kun det viste niveau. Højreklik for at tilpasse temaer, partikler og trækfølelse. Dette repo indeholder den selvstændige udskillelse fra dsh-think-speed.

## Hovedfunktioner

- Position, farver, partikler og forhåndsvisningsniveau opdateres sammen under træk; bekræftes først ved slip, med tilbagerulning ved afbrudt gestus
- Når Auto er valgt, er træk kun dekorativt og overskriver aldrig modellens Auto; valg af et konkret niveau gendanner manuel styring
- 4 trækfølelser (hurtig/ren/fuld/blød snap), 3-farvegradienter, 4 partikelformer og 4 kombinerbare effekter
- Tastaturtilgængelig (pile, Home/End); højrekliksindstillinger gælder straks og gemmes i den aktuelle klient

## Hurtig start

DSH Desktop: Indstillinger → Plugins → Tilføj plugin, indtast `dsh-codex-effort-slider`, afslut derefter DSH helt og åbn igen.
Windows ZIP: pak release-ZIP ud i en fast mappe, kør `install.cmd`, og åbn DSH igen.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; test: `npm test` (Node 22+).
Højreklik på skyderen for indstillinger; på touchskærm virker langtryk eller Shift+F10 med tastaturfokus også.

## Systemkrav

DeepSeek Harness (Desktop eller anden profil) med en model der understøtter ræsonneringsniveauer; Node.js 22+ til udvikling.

## Noter

- Afslut DSH helt og åbn igen efter installation; skyderen vises under modeller der understøtter ræsonneringsindsats.
- Dette repo er en fork / selvstændig udskillelse af Microqian2th/dsh-codex-effort-slider (MIT).

## Licens og kreditering

[MIT](LICENSE); opstrøms Microqian2th/dsh-codex-effort-slider er ligeledes MIT, se CONTRIBUTORS.md.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](README.md)

