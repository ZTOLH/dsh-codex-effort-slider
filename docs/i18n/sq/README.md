[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Shpërthimi i përpjekjeve të arsyesimit DSH (standalone në stilin e Kodeksit)

Shton një shkarkim të përpjekjes së arsyetimit në stilin e Kodeksit në menunë e modelit DeepSeek Harness. Ngjyra, pluhuri ylli dhe niveli i parë ndjekin butonin ndërsa tërhiqni, dhe vetëm niveli i treguar aplikohet kur lëshoheni. Klikoi me të djathtë për të personalizuar temat, grimcat dhe ndjenjën e tërheqjes. Ky repo mban ndarjen e pavarur nga shpejtësia e mendimit dsh.

## Karakteristikat

- Pozicioni, ngjyra, grimcat dhe nivelet e paraqitjes përditësohen së bashku gjatë tërheqjes; i kryer vetëm në lirimin, me kthesë nëse gjesti është anuluar
- Kur Auto është zgjedhur, tërheqja është vetëm dekorative dhe kurrë nuk e mbron Autonë të siguruar nga modeli; zgjedhja e një niveli konkreti rikthehet kontrollin manual
- 4 ndjenja të tërheqjes (shpejtë/i pastër/ i plotë/ i qetë), gradientet me 3 ngjyra, 4 forma grimca dhe 4 efekte të paluajshme
- Klavare e arritshme (thirat, Home/End); cilësimet me klikim të djathtë zbatohen menjëherë dhe vazhdojnë në klientin aktual

## Filloni shpejt

DSH Desktop: Setting → Plugins → Add Plugin, enter `dsh-codex-effort-slider`, pastaj tërhiqet plotësisht dhe rihapni DSH.
Windows ZIP: nxjerrni ZIP-in e lirimit në një dosje të përhershme, drejtohuni `install.cmd`, pastaj rihapni DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testime: `npm test` (Node 22+).
Klikoni me të djathtë në shkarkimin e vendosjeve; shtypje të gjatë në prekje ose Shift+F10 me fokusin e klaviaturës gjithashtu funksionon.

## Kërkesat

DeepSeek Harness (Desktop ose një profil tjetër) me një model që mbështet përpjekjet e arsyetimit; Node.js 22+ për zhvillim.

## Notat

- Lëvizja e plotë dhe rihapja e DSH pas instalimit; shkarkimi shfaqet nën modelet që mbështesin përpjekjen e arsyetimit.
- Ky depo është një ndarje e forcës / të pavarur e Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); sipër-shtriu Microqian2th/dsh-codex-effort-slider është gjithashtu MIT, shih CONTRIBUTORS.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

