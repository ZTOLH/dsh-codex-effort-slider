[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Nambahkeun hiji gaya Codex alesan usaha slaider ka menu model DeepSeek Harness. Warna, stardust jeung tingkat previewed nuturkeun kenop anjeun sered, sarta ngan tingkat ditémbongkeun ieu dilarapkeun dina release. katuhu-klik pikeun ngaropea téma, partikel jeung sered ngarasa. repo Ieu nahan pamisah mandiri ti dsh-pamikiran-speed.

## Fitur-fitur

- Posisi, warna, partikel jeung tingkat sawangan update babarengan bari nyeret; ngan komitmen dina pelepasan, kalawan rollback lamun gesture nu dibatalkeun
- Lamun otomatis dipilih, nyeret téh hiasan wungkul jeung pernah overrides nu model-disadiakeun otomatis; milih tingkat beton restores kontrol manual
- 4 tarik karasa (gancang / bersih / pinuh / lemes snap), 3 warna gradién, 4 bentuk partikel jeung 4 épék stackable
- keyboard diaksés (panah, Home/End); setélan klik katuhu nerapkeun instan jeung persist dina klien ayeuna

## Mimiti Gancang

DSH Desktop: Setélan → Plugins → Tambahkeun Plugin, asupkeun `dsh-codex-effort-slider`, teras kaluar lengkep sareng muka deui DSH.
Windows ZIP: extract the release ZIP to a permanent folder, run `install.cmd`, then reopen DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tés: `npm test` (Node 22+).
Klik katuhu dina slider pikeun setélan; panjang-pencét di touch atawa Shift+F10 jeung fokus keyboard ogé jalan.

## Syarat

DeepSeek Harness (Desktop atawa profil séjénna) kalawan modél anu ngarojong usaha penalaran; Node.js 22+ pikeun pangwangunan.

## Catetan

- Lengkep kaluar jeung muka deui DSH sanggeus instalasi; slaider nembongan dina model nu ngarojong usaha alesan.
- Repository ieu mangrupa fork/standalone split of Microqian2th/dsh-codex-effort-slider (MIT).

## Lisénsi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ogé MIT, tingali CONTRIBUTORS.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

