[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · **吳語** · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider（Codex 风格独立版）

勒 DeepSeek Harness 模型菜单里加 Codex 风格 reasoning effort 滑杆。拖个辰光颜色、星尘搭预览级别跟牢旋钮走，放脱才套用显示出来个级别。右键可改主题、粒子搭拖个手感。本库是从 dsh-think-speed 拆出来个独立部分。

## 主要特點

- 拖辰光位置、颜色、粒子搭预览级别一齐更新；放脱才确认，手势取消会回滚
- 选 Auto 个辰光拖只是装饰，勿会盖过模型给个 Auto；选具体级别就转回手动控制
- 4 种拖个手感（fast/clean/full/smooth snap）、3 色渐变、4 种粒子形状搭 4 种可叠加效果
- 键盘也用得（方向键、Home/End）；右键设置马上生效并存勒现用客户端

## 快點開始

DSH Desktop：Settings → Plugins → Add Plugin 填 `dsh-codex-effort-slider`，完全退出 DSH 再打开。
Windows ZIP：拿发行 ZIP 解到永久目录，跑 `install.cmd`，再开 DSH。
CLI：`dsh plugin --profile tui add dsh-codex-effort-slider`；测试：`npm test`（Node 22+）。
右键滑杆开设置；触屏长揿或键盘聚焦时 Shift+F10 也好用。

## 系統要求

支持 reasoning efforts 模型个 DeepSeek Harness（Desktop 或其他配置）；开发要 Node.js 22+。

## 當心點

- 装好要完全退出再开 DSH；滑杆会勒支持 reasoning effort 个模型下头出现。
- 本库是 Microqian2th/dsh-codex-effort-slider（MIT）个分支／独立拆出。

## 授權搭致謝

[MIT](LICENSE)；上头 Microqian2th/dsh-codex-effort-slider 也是 MIT，看 CONTRIBUTORS.md。

---

再詳細點、截圖搭技術說明，請看 [完整個中文文檔](README.md)

