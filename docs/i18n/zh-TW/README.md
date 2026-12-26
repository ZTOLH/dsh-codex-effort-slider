[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH 推理等級滑條（Codex 風格拆分版）

為 DeepSeek Harness 的模型選單加上一條 Codex 風格的推理等級滑條。拖動實時預覽配色、星塵與檔位，鬆手才應用看到的檔位；右鍵可換配色、粒子特效與拖動手感。本倉庫是從 dsh-think-speed 獨立出來的原始外掛拆分版。

## 核心功能

- 拖動時位置、顏色、粒子與預覽檔位同步變化，鬆手才寫回；手勢被取消時撤銷預覽
- 選中 Auto 時拖動只改變裝飾，不覆蓋模型提供的 Auto；切回具體檔位恢復手動調節
- 4 種手感（快速/簡潔/完整/平滑吸附）、三色漸變、4 種粒子形狀與 4 類可疊加特效
- 鍵盤可達（方向鍵、Home/End），右鍵選單即時生效並儲存在當前客戶端

## 快速開始

DSH Desktop：「设置 → 插件 → 添加插件」輸入 `dsh-codex-effort-slider`，完全退出並重開 DSH。
Windows ZIP：下載發行頁 ZIP 解壓到長期目錄，雙擊 `install.cmd` 後重開 DSH。
CLI：`dsh plugin --profile tui add dsh-codex-effort-slider`；開發測試 `npm test`（Node 22+）。
右鍵滑條開啟設定；觸屏長按、鍵盤 Shift+F10 同樣可開啟。

## 系統需求

DeepSeek Harness（Desktop 或其他 profile），支援推理等級的模型；開發需 Node.js 22+。

## 注意事項

- 安裝後需完全退出並重開 DSH，滑條出現在支援推理等級的模型選單中。
- 本倉庫為 Microqian2th/dsh-codex-effort-slider 的 fork / 拆分版（MIT）。

## 授權與致謝

[MIT](../../../LICENSE)；上游 Microqian2th/dsh-codex-effort-slider 亦為 MIT，貢獻者見 CONTRIBUTORS.md。

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](../../../README.md)

