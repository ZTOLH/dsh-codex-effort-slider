[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

De Codex-style reasoning effort slider to the DeepSeek Harness model menu ka ho. Kɔla, nsoromma mfuturo ne level a w'ahwɛ no di knob no akyi bere a wo twe no, na level a ɛda adi no nkutoo na wɔde di dwuma wɔ release so. Right-click de siesie themes, particles ne drag feel. Saa repo yi kura standalone split from dsh-think-speed.

## Nneɛma a ɛwɔ hɔ

- Position, colour, particles and preview level update together while dragging; only committed on release, with rollback if the gesture is canceled
- Sɛ Auto yɛ nea wɔpaw no a, twe no yɛ ahosiesie nko na ɛnni model-provided Auto so da; concrete level paw de manual control san ba
- 4 drag feels (fast/clean/full/smooth snap), 3-color gradients, 4 particle shapes and 4 stackable effects
- Keyboard a wobɛtumi de adi dwuma (nsateaa, Home/End); right-click settings yɛ adwuma ntɛmntɛm na ɛtra so wɔ client no mu

## Ahyɛase a Ɛtwa Ntɛm

DSH Desktop: Settings → Plugins → Add Plugin, hyɛ `dsh-codex-effort-slider` mu, na afei gyae ne nyinaa na bue DSH bio.
Windows ZIP: twe ZIP a w'ayi no adi no kɔ folder a enni awiei mu, na di `install.cmd` so, na san bue DSH bio.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tests: `npm test` (Node 22+).
Twe klike nifa so wɔ slider no so na woatumi ahwehwɛ settings; long-press on touch anaa Shift+F10 a keyboard focus nso yɛ adwuma.

## Nsεm a wɔde di dwuma

DeepSeek Harness (Desktop anaa profile foforo) a ɔwɔ model a ɛboa reasoning mmɔdenbɔ; Node.js 22+ ma development.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Sɛ wo si DSH wie a, gyae no koraa na sane bue; slider no pue wɔ models a ɛboa reasoning effort no ase.
- Saa akoraeɛ yi yɛ ɔfã bi a ɛyɛ Microqian2th/dsh-codex-effort-slider (MIT).

## Adwumayɛ ho agyinatuo ne nkontaabu

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider nso yɛ MIT, hwɛ CONTRIBUTORS.md.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

