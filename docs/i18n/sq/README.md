[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (modeli Codex-style standalone)

Shton një skale të forës së përfshirjes të Codex në menyën e modelit DeepSeek Harness. Kolori, stardust dhe nivelin e parë shfaqen me këmbëtë ashtu si që e dërgon, dhe vetëm nivelin i shfaqur aplikohet në rilindjen. Kliko me të drejtë për të përfshirë temat, partikulat dhe shpëtimin e këmbës.

## Karakteristikat

- Pozita, kolori, partikulat dhe nivelin e parë aktualizohen njëherë kur ju rrotësoni; aktualizohen vetëm në rilindje, me anë të rëndësishëm në rast se gjëja e këmbës është anuluar.
- Në rastin kur "Auto" është zgjedhur, rrotësimi është vetëm i shpëtimi dhe nuk e mbahet nga Auto që oferohet nga modeli; zgjedhja e një nivel të thjeshtë ripërcakton kontrollin manual.
- 4 rrotësimi i këmbës (shpejt, i theksuar, plot, shpëtimi i shkëlqimit), 3 gradazhë kolori, 4 formë partikulare dhe 4 efekte që mund të kombinojnë.
- I përfshirë në kompjuterin e dërgimit (të dhëna, Home/End); vendosja e shtimeve me të drejtë aplikohet imediat dhe persiston në klientin aktual.

## Filloni shpejt

DSH Desktop: Settings → Plugins → Add Plugin, shto `dsh-codex-effort-slider`, pastaj më shumë të kthyes dhe rikthye DSH.
ZIP i Windowsit: ekstruhi ZIP të rilindjes në një folder permanent, krye `install.cmd`, pastaj rikthye DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testet: `npm test` (Node 22+).
Kliko me drejtim të mëdhenj në sliderin e aftësive; mbledhje e gjatë në rrethim ose Shift+F10 me fokus i klaxuar i ketu gjithashtu funksionon.

## Kërkesat

DeepSeek Harness (Desktop ose profili tjetër) me një model që mbahet afatës së përfshirjes; Node.js 22+ për zhvillim.

## Notat

- Mëngjezohet plotësisht dhe lësho DSH pas instalimit; slideri shfaqet në modelin që mbahet afatës së përfshirjes.
- Kjo repozitare është një fork / zëvendësim i përgjithshëm i Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider i mësipërme është gjithashtu MIT, shih CONTRIBUTORS.md.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

