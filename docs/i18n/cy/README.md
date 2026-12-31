[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Standalone yn steil Codex)

Mae'n ychwanegu sleidydd ymdrech rhesymu o arddull Codex i ddewislen model DeepSeek Harness. Mae lliwiau, gwyntoedd sêr a'r lefel rhagolwg yn dilyn y botwm wrth ichi dynnu, ac dim ond y lefel a ddangosir sy'n cael ei gymhwyso ar ryddhau. Cliciwch â'r dde i addasu themâu, gronynnau a theimlad tynnu. Mae'r repo hwn yn dal yr adran annibynnol o dsh-think-speed.

## Mae'r nodweddion

- Mae lleoliad, lliw, gronynnau a lefel rhagolwg yn cael eu diweddaru gyda'i gilydd wrth gludo; dim ond wedi'u ymrwymo ar ôl ei ryddhau, gydag ailgychwyn os caiff yr ymgyrch ei ganslo
- Pan fydd Auto yn cael ei ddewis, mae tynnu'n addurniadol yn unig ac nid yw byth yn ailgyflwyno'r model a ddarperir gan Auto; mae dewis lefel concrit yn adfer rheolaeth llaw
- Mae 4 yn teimlo'n dwyn (clymach/glan/llawn/snap llyfn), 3 gradienti lliw, 4 siâp gronynnau a 4 effeithiau sy'n gallu eu gosod ar wahân
- Mae'r bysellfwrdd yn hygyrch ( saethau, Home/End); mae gosodiadau cliciwch i'r dde yn cael eu cymhwyso ar unwaith ac yn parhau yn y cleient presennol

## Dechreuad cyflym

Bwrdd gwaith DSH: Gosodiadau → Plugins → Ychwanegwch Plugin, ewch i mewn i `dsh-codex-effort-slider`, yna ymadael yn llawn a ailagor DSH.
Windows ZIP: tynnu'r ZIP rhyddhau i ffolder parhaol, rhedeg `install.cmd`, ac yna ailagor DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; profion: `npm test` (Nod 22+).
Cliciwch i'r dde ar y sleidder ar gyfer gosodiadau; mae pwys hir ar gyffwrdd neu Shift+F10 gyda ffocws bysellfwrdd hefyd yn gweithio.

## Gofynion

DeepSeek Harness (Desktop neu broffil arall) gyda model sy'n cefnogi ymdrechion rhesymu; Node.js 22+ ar gyfer datblygu.

## Nodynnau

- Cwblhau DSH yn llwyr a'i ailagor ar ôl ei osod; mae'r sleidder yn ymddangos o dan fodelau sy'n cefnogi ymdrech rhesymu.
- Mae'r cronfa hon yn rhad ac am ddim o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); mae Microqian2th/dsh-codex-effort-slider i fyny'r afon hefyd yn MIT, gweler CONTRIBUTORS.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

