[简体中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Adds a Codex-style reasoning effort slider to the DeepSeek Harness model menu. Colors, stardust and the previewed level follow the knob as you drag, and only the shown level is applied on release. Right-click to customize themes, particles and drag feel. This repo holds the standalone split from dsh-think-speed.

## Key Features

- Position, color, particles and preview level update together while dragging; only committed on release, with rollback if the gesture is cancelled
- When Auto is selected, dragging is decorative only and never overrides the model-provided Auto; choosing a concrete level restores manual control
- 4 drag feels (fast/clean/full/smooth snap), 3-color gradients, 4 particle shapes and 4 stackable effects
- Keyboard accessible (arrows, Home/End); right-click settings apply instantly and persist in the current client

## Quick Start

DSH Desktop: Settings → Plugins → Add Plugin, enter `dsh-codex-effort-slider`, then fully quit and reopen DSH.
Windows ZIP: extract the release ZIP to a permanent folder, run `install.cmd`, then reopen DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tests: `npm test` (Node 22+).
Right-click the slider for settings; long-press on touch or Shift+F10 with keyboard focus also works.

## Requirements

DeepSeek Harness (Desktop or another profile) with a model that supports reasoning efforts; Node.js 22+ for development.

## Notes

- Fully quit and reopen DSH after installation; the slider appears under models that support reasoning effort.
- This repository is a fork / standalone split of Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credits

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider is also MIT, see CONTRIBUTORS.md.

---

For full details, screenshots and technical notes, see [Full Chinese documentation](README.md)
