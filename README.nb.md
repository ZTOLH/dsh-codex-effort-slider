[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · **Norsk bokmål** · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Skyver for resoneringsinnsats (Codex-stil, frittstående)

Legger til en Codex-stil skyver for resoneringsinnsats i DeepSeek Harness' modellmeny. Farger, stjernestøv og forhåndsvist nivå følger knotten mens du drar, og ved slipp brukes bare det viste nivået. Høyreklikk for å tilpasse temaer, partikler og dragfølelse. Dette repoet inneholder den frittstående utskillelsen fra dsh-think-speed.

## Hovedfunksjoner

- Posisjon, farger, partikler og forhåndsvisningsnivå oppdateres sammen under drag; bekreftes først ved slipp, med tilbakerulling ved avbrutt gest
- Når Auto er valgt, er drag kun dekorativt og overskriver aldri modellens Auto; valg av et konkret nivå gjenoppretter manuell styring
- 4 dragfølelser (rask/ren/full/myk snapp), 3-fargegradienter, 4 partikkelformer og 4 kombinerbare effekter
- Tastaturtilgjengelig (piltaster, Home/End); høyreklikksinnstillinger gjelder umiddelbart og lagres i gjeldende klient

## Hurtigstart

DSH Desktop: Innstillinger → Plugins → Legg til plugin, skriv `dsh-codex-effort-slider`, avslutt deretter DSH helt og åpne på nytt.
Windows ZIP: pakk ut release-ZIP i en permanent mappe, kjør `install.cmd`, og åpne DSH på nytt.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tester: `npm test` (Node 22+).
Høyreklikk på skyveren for innstillinger; på pekeskjerm fungerer langtrykk eller Shift+F10 med tastaturfokus også.

## Systemkrav

DeepSeek Harness (Desktop eller annen profil) med en modell som støtter resoneringsnivåer; Node.js 22+ for utvikling.

## Merknader

- Avslutt DSH helt og åpne på nytt etter installasjon; skyveren vises under modeller som støtter resoneringsinnsats.
- Dette repoet er en fork / frittstående utskillelse av Microqian2th/dsh-codex-effort-slider (MIT).

## Lisens og kredittering

[MIT](LICENSE); oppstrøms Microqian2th/dsh-codex-effort-slider er også MIT, se CONTRIBUTORS.md.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](README.md)

