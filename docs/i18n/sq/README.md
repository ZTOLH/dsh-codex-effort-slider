[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Shton një rrëshqitës të përpjekjes së arsyetimit në stilin e Kodeksit në menunë e modelit DeepSeek Harness. Ngjyra, pluhuri i yjeve dhe niveli i parazgjedhur ndjekin butonin ndërsa tërhiqeni, dhe vetëm niveli i treguar zbatohet kur lirohet. Kliko me të djathtë për të personalizuar temat, grimcat dhe ndjesinë e tërheqjes. Ky repo mban ndarjen e pavarur nga shpejtësia e mendimit.

## Karakteristikat

- Pozicioni, ngjyra, grimcat dhe niveli i paraqitjes së përditësimit së bashku gjatë tërheqjes; të angazhuar vetëm në lirimin, me kthim mbrapsht nëse gjesti anulohet
- Kur Auto është zgjedhur, tërheqja është vetëm dekorative dhe kurrë nuk e tejkalon modelin të siguruar nga Auto; zgjedhja e një niveli konkret rivendos kontrollin manual
- 4 ndjenja të tërheqjes (të shpejtë / të pastër / të plotë / të qetë), gradientë me 3 ngjyra, 4 forma grimcash dhe 4 efekte të grumbullueshme
- Tastiera e arritshme (shigjeta, Home/End); cilësimet me klik të djathtë aplikohen menjëherë dhe vazhdojnë në klientin aktual

## Filloni shpejt

DSH Desktop: Settings → Plugins → Add Plugin, enter `dsh-codex-effort-slider`, then fully quit and reopen DSH.
Windows ZIP: nxjerr ZIP-in e lëshimit në një dosje të përhershme, drejto `install.cmd`, pastaj rihap DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; teste: `npm test` (Node 22+).
Kliko me të djathtë në rrëshqitësin për cilësimet; shtypni gjatë në prekje ose Shift + F10 me fokusim të tastierës gjithashtu funksionon.

## Kërkesat

DeepSeek Harness (Desktop ose profil tjetër) me një model që mbështet përpjekjet e arsyetimit; Node.js 22+ për zhvillim.

## Notat

- Mbyllni plotësisht dhe rihapni DSH pas instalimit; lëvizësi shfaqet nën modelet që mbështesin përpjekjen e arsyetimit.
- Ky depo është një ndarje e forcës / të pavarur e Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider është gjithashtu MIT, shih CONTRIBUTORS.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

