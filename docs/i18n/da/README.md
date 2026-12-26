[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); opstrøms Microqian2th/dsh-codex-effort-slider er ligeledes MIT, se CONTRIBUTORS.md.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](../../../README.md)

