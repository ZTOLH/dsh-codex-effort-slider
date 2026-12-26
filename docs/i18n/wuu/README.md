[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE)；上头 Microqian2th/dsh-codex-effort-slider 也是 MIT，看 CONTRIBUTORS.md。

---

再詳細點、截圖搭技術說明，請看 [完整個中文文檔](../../../README.md)

