[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

E vakuria e dua na Codex-style ni vakasama na sasaga slider ki na DeepSeek Harness ivakaraitaki menu. Roka, stardust kei na previewed na ivakatagedegede muria na iqaqalo me vaka o draiva, ka sa vakayagataki ga na ivakatagedegedetaki ena kena vagalalataki. Kiliki matau me vakarawarawataka na themes, particles and drag feel. Na repo oqo e taura tu na standalone split from dsh-think-speed.

## iTuvatuva

- Na itutu, roka, na iwasewase kei na ivakatagedegede ni railesuva vakavoleka ena gauna ni dragging; walega ni vakadeitaki ena kena vagalalataki, vata kei na rollback kevaka e bokoci na ivakatakilakila
- Ni sa digitaki na Auto, dragging is decorative only and never overrides the model-provided Auto; digitaka e dua na ivakatagedegede ni sima ena vakalesuya mai na livaliva lewa
- E 4 na dreta (totolo/savasava/toso vinaka), 3 roka gradients, 4 irairai ni mataniciva kei na 4 stackable na revurevu
- Na piano livaliva e rawa ni vakayagataki (arrows, Home/End); na ituvatuva ni kiliki ena imatau e taurivaki sara ga ka tiko ga ena gauna oqo client

## Tekivu totolo

Desktop ni DSH: Na ituvatuva → Plugins → Add Plugin, vakacuruma na `dsh-codex-effort-slider`, qai biuta vakadua ka dolava tale na DSH.
Windows ZIP: extract the release ZIP to a permanent folder, run `install.cmd`, qai dolava tale na DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; veivakatovolei: `npm test` (Node 22+).
Ena kiliki matau ena slider me baleta na ituvatuva; toso balavu ena tara se Shift+F10 vata kei na idola ni piano livaliva e cakacaka talega.

## Na ka e gadrevi

DeepSeek Harness (Desktop se dua tale na itukutuku) ena dua na ivakaraitaki e tokona na sasaga ni vakasama; Node.js 22+ me baleta na veivakatorocaketaki.

## iVakamacala

- Vakaotia taucoko ka dolava tale na DSH ni oti na kena vakacurumi; e basika na slider ena ruku ni ivakaraitaki era tokona na sasaga ni vakasama.
- Na repository oqo e dua na forks / tu vakataki koya ni Microqian2th/dsh-codex-effort-slider (MIT).

## Laivani & iTaukei

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider e MIT talega, raica na CONTRIBUTORS.md.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

