[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Llithrydd Ymdrech Rhesymu DSH (yn null Codex ar ei ben ei hun)

Yn ychwanegu llithrydd ymdrech rhesymu arddull Codex i ddewislen model DeepSeek Harness. Mae lliwiau, stardust a'r lefel a ragwelwyd yn dilyn y bwlyn wrth i chi lusgo, a dim ond y lefel a ddangosir sy'n cael ei gymhwyso ar ôl ei ryddhau. De-gliciwch i addasu themâu, gronynnau a theimlad llusgo. Mae'r repo hwn yn dal y rhaniad annibynnol o dsh-think-speed.

## Mae'r nodweddion

- Safle, lliw, gronynnau a diweddariad lefel rhagolwg gyda'i gilydd wrth lusgo; dim ond wedi'i ryddhau y caiff ei ymrwymo, gan ddychwelyd os caiff yr ystum ei ganslo
- Pan ddewisir Auto, mae llusgo yn addurniadol yn unig ac nid yw byth yn diystyru'r Auto a ddarperir gan fodel; mae dewis lefel concrit yn adfer rheolaeth â llaw
- 4 teimlad llusgo (lamp cyflym / glân / llawn / llyfn), graddiannau 3 lliw, 4 siâp gronynnau a 4 effaith y gellir eu stacio
- Cyrchu bysellfwrdd (saethau, Cartref/Diwedd); mae gosodiadau clic-dde yn berthnasol ar unwaith ac yn parhau yn y cleient presennol

## Dechreuad cyflym

Bwrdd Gwaith DSH: Gosodiadau → Ategion → Ychwanegu Ategyn, nodwch `dsh-codex-effort-slider`, yna rhoi'r gorau iddi yn llawn ac ailagor DSH.
Windows ZIP: tynnwch y ZIP rhyddhau i ffolder parhaol, rhedeg `install.cmd`, yna ailagor DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; profion: `npm test` (Nôd 22+).
De-gliciwch y llithrydd ar gyfer gosodiadau; Mae'r wasg hir ar gyffwrdd neu Shift+F10 gyda ffocws bysellfwrdd hefyd yn gweithio.

## Gofynion

DeepSeek Harness (Penbwrdd neu broffil arall) gyda model sy'n cefnogi ymdrechion rhesymu; Node.js 22+ i'w datblygu.

## Nodynnau

- Rhoi'r gorau iddi yn llawn ac ailagor DSH ar ôl ei osod; mae'r llithrydd yn ymddangos o dan fodelau sy'n cefnogi ymdrech resymu.
- Mae'r ystorfa hon yn fforch/rhaniad annibynnol o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); i fyny'r afon Microqian2th/dsh-codex-ymdrech-slider hefyd yn MIT, gweler CONTRIBUTORS.md.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

