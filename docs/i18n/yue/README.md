[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider（Codex 風格獨立版）

喺 DeepSeek Harness 模型選單加入 Codex 風格 reasoning effort 滑桿。拖嗰陣顏色、星塵同預覽級別會跟住旋鈕行，放開先套用顯示出嚟嗰級。右鍵可自訂主題、粒子同拖动手感。本庫係由 dsh-think-speed 拆出嚟嘅獨立部分。

## 主要特色

- 拖動時位置、顏色、粒子同預覽級別同步更新；放開先確認，手勢取消會回滾
- 揀 Auto 時拖動只係裝飾，唔會蓋過模型提供嘅 Auto；揀具體級別就返返手動控制
- 4 種拖动手感（fast/clean/full/smooth snap）、3 色漸層、4 種粒子形狀同 4 種可疊加效果
- 支援鍵盤（方向鍵、Home/End）；右鍵設定即時生效並存喺現用客戶端

## 快速開始

DSH Desktop：Settings → Plugins → Add Plugin 輸入 `dsh-codex-effort-slider`，完全退出 DSH 再開。
Windows ZIP：將發行 ZIP 解壓去永久資料夾，行 `install.cmd`，再開 DSH。
CLI：`dsh plugin --profile tui add dsh-codex-effort-slider`；測試：`npm test`（Node 22+）。
右鍵滑桿開設定；觸控長撳或鍵盤聚焦時 Shift+F10 亦得。

## 系統要求

支援 reasoning efforts 模型嘅 DeepSeek Harness（Desktop 或其他設定檔）；開發需 Node.js 22+。

## 注意事項

- 裝完要完全退出再開 DSH；滑桿會喺支援 reasoning effort 嘅模型下面出現。
- 本庫係 Microqian2th/dsh-codex-effort-slider（MIT）嘅分支／獨立拆分。

## 授權同致謝

[MIT](../../../LICENSE)；上遊 Microqian2th/dsh-codex-effort-slider 亦係 MIT，見 CONTRIBUTORS.md。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](../../../README.md)

