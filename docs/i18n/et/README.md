[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH põhjendusvõimsuse liikuv (kodex-stüüpil üksinda)

Lisatakse DeepSeek Harness'i mudeli menüüsse Codex-stüüli mõttejõupingutuse liikuva. Värvid, staarstaust ja eelnäitavat taset järgivad nuppu, kui sa tõmbad, ja ainult näidatud taseme rakendatakse vabastamisel. Paremale kliigile, et kohandada teemasid, osakesi ja tõmmata tunnet. See repo hoiab iseseisvat lahutust dsh- mõtlemise kiirusest.

## Eesmärgid

- Pinge, värv, osakesed ja esivaate taseme ajakohastamine koos tõmbamise ajal; tehakse ainult vabastamisel, tagasi pöörates, kui käitus tühistatakse
- Auto valiku korral on tõmbamine ainult dekoratiivne ja ei ületa kunagi mudeliga pakutava Autot; konkreetse taseme valimine taastab manuaalse juhtimise
- 4 tõmbust (nõus/puhas/täis/lahe plahvatus), 3 värvi gradient, 4 osakeste kuju ja 4 pakitava efekti
- Klaviatuur on kättesaadav (näed, kodukliini/peakäik); parema klõpsimise seadistused kehtivad kohe ja püsivad praeguses kliendis

## Kiire algus

DSH Desktop: Seadused → Plugins → Lisage Plugin, sisestage `dsh-codex-effort-slider`, seejärel lõpetage ja avage uuesti DSH.
Windows ZIP: eemaldage vabastamise ZIP püsivasse kandigisse, käivitage `install.cmd` ja avage seejärel uuesti DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; katsed: `npm test` (nod 22+).
Parem klõpsake näitelehti seadistuste jaoks; lühiajaline paistab puudutus või Shift+F10 klaviaturga keskendumine.

## Nõuded

DeepSeek Harness (desktop või muu profiil) modeliga, mis toetab mõtteviisi; Node.js 22+ arendamiseks.

## Märkused

- Pärast paigaldamist lõpetada ja uuesti avada DSH; liikuv näitaja ilmub mudelite all, mis toetavad mõtteviisi.
- See repository on Microqian2th/dsh-codex-effort-slider (MIT) forki / iseseisva jagamine.

## Litsents ja krediidid

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider on ka MIT, vt CONTRIBUTORS.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

