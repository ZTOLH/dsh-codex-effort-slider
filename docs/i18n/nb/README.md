[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); oppstrøms Microqian2th/dsh-codex-effort-slider er også MIT, se CONTRIBUTORS.md.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](../../../README.md)

