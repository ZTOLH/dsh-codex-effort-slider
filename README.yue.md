[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · **粵語** · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE)；上遊 Microqian2th/dsh-codex-effort-slider 亦係 MIT，見 CONTRIBUTORS.md。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](README.md)

