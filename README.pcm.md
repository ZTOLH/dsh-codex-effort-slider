[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · **Nigerian Pidgin** · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

E dey add Codex-style reasoning effort slider to DeepSeek Harness model menu. As you drag am, color, stardust and preview level dey follow di knob, and only di level wey show na e go apply when you release. Right-click to customize themes, particles and drag feel. Dis repo na di standalone split from dsh-think-speed.

## Di Main Thing Dem

- Position, color, particles and preview level dey update together while you drag; e only commit when you release, with rollback if gesture cancel
- When Auto dey selected, dragging na decoration only and e no go override di model Auto; choosing concrete level go restore manual control
- 4 drag feels (fast/clean/full/smooth snap), 3-color gradients, 4 particle shapes and 4 effects wey fit stack
- Keyboard accessible (arrows, Home/End); right-click settings dey apply immediately and dey persist for current client

## How to Start Am Quick

DSH Desktop: Settings → Plugins → Add Plugin, enter `dsh-codex-effort-slider`, then quit DSH completely and open am again.
Windows ZIP: extract di release ZIP to permanent folder, run `install.cmd`, then open DSH again.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tests: `npm test` (Node 22+).
Right-click di slider for settings; long-press for touch or Shift+F10 with keyboard focus also dey work.

## Wetin You Need

DeepSeek Harness (Desktop or other profile) with model wey support reasoning efforts; Node.js 22+ for development.

## Take Note

- Quit and reopen DSH completely after installation; di slider go show under models wey support reasoning effort.
- Dis repo na fork / standalone split of Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credit

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider also MIT, check CONTRIBUTORS.md.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](README.md)

