[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ystyrrwr Ymdrech rhesymol DSH (yn unigryw ar y ffurf y Codeg)

Mae'r fideo hwn yn dod â'r ddalwr ymdrech rhesymeg fel Codex i'r menu model DeepSeek Harness. Mae lliwiau, llwch seren a'r lefel rhagolwg yn dilyn y botwm wrth i chi dorri, ac dim ond y lefel a ddangosir sy'n cael ei gymhwyso ar ryddhad. Cliciwch ar dde i addasu mau, partïculloedd a deimlo drag. Mae'r repo hon yn cadw'r rhan unigol o gyflymder meddwl dsh.

## Mae'r nodweddion

- Mae'r pwysgrwydd, lliw, partïcilau a lefel rhagolwg yn cael eu diweddaru gyda'i gilydd wrth ddal; dim ond ar ôl rhyddhau, gyda'r ail-rhain os caiff y gestus ei ddileu
- Pan fydd Auto yn cael ei ddewis, mae'r dorri yn ddisgwyl yn unig ac nid yw byth yn gorfod yr Auto a ddarperir gan y model; dewis lefel betyn yn adfer rheolaeth llaw
- 4 teimlad o ddisgwyl (sym/lan/ylwyr/gwysau), gradyentiau 3-color, 4 ffurf partrigil a 4 effeithiau stylo
- Clawdwedd hygyrch (arrows, Home/End); mae lleoliadau cliciwch ar y dde yn cael eu gweithredu ar unwaith ac yn parhau yn y cleient presennol

## Dechreuad cyflym

Desktop DSH: Adrannau → Plugins → Add Plugin, nodi `dsh-codex-effort-slider`, yna rhoi'r gorau i gyd a agor DSH yn ôl.
Windows ZIP: tynnu'r rhyddhad ZIP i ffolder parhaol, rhedeg `install.cmd`, yna ail-agor DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; profiadau: `npm test` (Node 22+).
Cliciwch ar y sleidwr dde i osod; cyfyngu hir ar touch neu Shift+F10 gyda thoriad bysedd hefyd yn gweithio.

## Gofynion

DeepSeek Harness (Desktop neu proffil arall) gyda model sy'n cefnogi ymdrechion rhesymeg; Node.js 22+ ar gyfer datblygu.

## Nodynnau

- Gadewch i'r DSH gael ei roi ar ôl gosod a'i agor yn llawn; mae'r slider yn ymddangos o dan fodelau sy'n cefnogi ymdrech rhesymeg.
- Mae'r gofalfa hon yn fforc / rhannu unigol o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); yn uwchradd Microqian2th/dsh-codex-effort-slider hefyd yw MIT, gweler CONTRIBUTORS.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

