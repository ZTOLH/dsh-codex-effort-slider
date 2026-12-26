[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · **日本語** · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH 推論レベルスライダー（Codex 風スタンドアロン版）

DeepSeek Harness のモデルメニューに Codex 風の推論レベルスライダーを追加します。ドラッグ中は色・星くず・プレビュー等級が連動し、離した時点で表示された等級だけが適用されます。右クリックで配色・パーティクル・操作感を変更可能。dsh-think-speed から分離した独立版です。

## 主な機能

- ドラッグ中に位置・色・粒子・プレビュー等級が同期し、離したときだけ確定。ジェスチャー中断時はプレビューを取り消し
- Auto 選択時はドラッグが装飾のみでモデルの Auto を上書きしない。具体等級を選ぶと手動調整に復帰
- 4種の操作感(高速/シンプル/フル/スムーズスナップ)、3色グラデーション、4種の粒子形状と4種の重ね合わせ効果
- キーボード操作対応(矢印キー・Home/End)、右クリック設定は即時反映され現在のクライアントに保存

## クイックスタート

DSH Desktop: 設定 → プラグイン → プラグイン追加で `dsh-codex-effort-slider` を入力し、DSH を完全終了して再起動します。
Windows ZIP: リリース ZIP を恒久フォルダへ展開し `install.cmd` を実行して再起動。
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; テスト `npm test`(Node 22+)。
スライダーの右クリックで設定。タッチ長押し、フォーカス時の Shift+F10 でも開けます。

## 動作環境

推論レベル対応モデルがある DeepSeek Harness(Desktop 等)、開発には Node.js 22+。

## 注意事項

- インストール後は DSH を完全に終了して再起動してください。推論レベル対応モデルのメニューに表示されます。
- 本リポジトリは Microqian2th/dsh-codex-effort-slider(MIT) の fork / 分離版です。

## ライセンス・クレジット

[MIT](LICENSE); 上流 Microqian2th/dsh-codex-effort-slider も MIT、貢献者は CONTRIBUTORS.md 参照。

---

詳細・スクリーンショット・技術情報は [完全な中国語ドキュメント](README.md)
