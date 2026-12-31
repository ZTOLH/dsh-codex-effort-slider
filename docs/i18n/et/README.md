[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH põhjendatud pingete liug (Codex-stiilis iseseisev)

DeepSeek Harness'i mudeli menüüle lisatakse Codex-stiilis mõtteviisi liigutaja. Värvid, tähesilv ja eelvaade järgnevad nuppule, kui veate, ja ainult näidatud tase rakendub vabastamisel. Parem klikiga kohandada teemasid, osakesi ja vedamise tunnet. See repo hoiab iseseisvat jagunemist dsh-think-speed'ist.

## Eesmärgid

- Asukoht, värv, osakesed ja eelvaate taseme uuendamine koos vedamise ajal; kinnitatakse ainult vabastamisel, tagasilükkamisega, kui žest on tühistatud
- Kui on valitud Auto, tõmmatakse ainult dekoratiivselt ja ei ületa kunagi mudelis esitatud Auto; konkreetse taseme valimine taastab manuaalse juhtimise
- 4 tõmbetundlikkust (kiire/puhas/täis/lihke vahekäik), 3 värvi gradienti, 4 osakeste kuju ja 4 ülekandvat efekti
- Klaviatuuri ligipääsetav (pilved, Home/End); parempoolse klõpsimisega seaded rakendatakse koheselt ja püsivad praeguses kliendis

## Kiire algus

DSH töölaud: Seaded → Pluginid → Lisage plugin, sisestage `dsh-codex-effort-slider`, seejärel lõpetage täielikult ja avage uuesti DSH.
Windows ZIP: extrahida vabastamise ZIP püsivasse kausta, käivita `install.cmd` ja avage seejärel uuesti DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; katsed: `npm test` (noodi 22+).
Seadmete jaoks vajuta paremale nuppule; ka puudutusele pikalt vajutada või klaviatuuri fookusega Shift+F10 toimib.

## Nõuded

DeepSeek Harness (lauaarvuti või muu profiil) mudel, mis toetab põhjenduslikke jõupingutusi; Node.js 22+ arendamiseks.

## Märkused

- Lõpetage DSH täielikult ja avage see pärast paigaldamist uuesti; liugivirts ilmub põhjendusliku pingutuse toetavate mudelite all.
- See andmekogu on Microqian2th/dsh-codex-effort-slider (MIT) forki / iseseiseva jagunemise versioon.

## Litsents ja krediidid

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider on ka MIT, vt CONTRIBUTORS.md.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

