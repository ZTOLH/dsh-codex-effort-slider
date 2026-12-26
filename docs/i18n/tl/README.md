[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style, standalone)

Nagdaragdag ng Codex-style reasoning effort slider sa model menu ng DeepSeek Harness. Ang mga kulay, stardust at previewed na antas ay sumusunod sa knob habang hinihila, at sa pagpapalabas ay ang ipinapakitang antas lamang ang ina-apply. I-right click para i-customize ang themes, particles at drag feel. Ang repo na ito ay ang standalone split mula sa dsh-think-speed.

## Mga Pangunahing Tampok

- Ang posisyon, kulay, particle at preview level ay sabay na nag-u-update habang hinihila; nakakumpirma lamang sa pagpapalabas, may rollback kung kanselado ang galaw
- Kapag Auto ang napili, ang paghila ay pandekorasyon lamang at hindi kailanman ino-override ang Auto ng modelo; ang pagpili ng tiyak na antas ay nagbabalik ng manual control
- 4 na drag feel (mabilis/malinaw/buong/mahinang snap), 3-color gradients, 4 na hugis ng particle at 4 na stackable effects
- Na-accessible sa keyboard (arrows, Home/End); ang right-click settings ay agad na nag-a-apply at nananatili sa kasalukuyang client

## Mabilis na Pagsisimula

DSH Desktop: Settings → Plugins → Add Plugin, ilagay ang `dsh-codex-effort-slider`, pagkatapos ganap na isara at muling buksan ang DSH.
Windows ZIP: i-extract ang release ZIP sa permanenteng folder, patakbuhin ang `install.cmd`, pagkatapos muling buksan ang DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tests: `npm test` (Node 22+).
I-right click ang slider para sa settings; sa touch screen gumagana rin ang long press o Shift+F10 kapag naka-focus ang keyboard.

## Mga Kinakailangan sa System

DeepSeek Harness (Desktop o ibang profile) na may model na sumusuporta sa reasoning efforts; Node.js 22+ para sa development.

## Mga Tala

- Ganap na isara at muling buksan ang DSH pagkatapos i-install; lilitaw ang slider sa mga model na sumusuporta sa reasoning effort.
- Ang repo na ito ay fork / standalone split ng Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensya at Kredito

[MIT](../../../LICENSE); ang upstream Microqian2th/dsh-codex-effort-slider ay MIT rin, tingnan ang CONTRIBUTORS.md.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](../../../README.md)

