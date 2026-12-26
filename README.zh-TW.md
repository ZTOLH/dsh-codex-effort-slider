[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · **繁體中文**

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

[MIT](LICENSE)；上游 Microqian2th/dsh-codex-effort-slider 亦為 MIT，貢獻者見 CONTRIBUTORS.md。

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](README.md)

