[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (standalone gaya Kodex)

Tambahkeun hiji slider gaya Codex-ngajalankeun usaha ka menu model DeepSeek Harness. Warna, debu béntang jeung tingkat ditempo nuturkeun tombol bari anjeun seret, sarta ngan tingkat ditémbongkeun dilarapkeun dina release. Klik katuhu pikeun ngaropea téma, partikel jeung rasa seret. repo ieu nahan separated standalone ti dsh-mikir-speed.

## Fitur-fitur

- Posisi, warna, partikel jeung tingkat preview update babarengan bari ngagarap; ngan committed on release, kalawan rollback lamun gerakan nu dibolaykeun
- Nalika Auto dipilih, ngagulung ngan ukur hiasan sareng henteu pernah ngaleungitkeun Auto anu disayogikeun ku modél; milih tingkat beton mulih kontrol manual
- 4 sensing tarikan (gancang / bersih / pinuh / lemes snap), gradién 3-warna, 4 bentuk partikel jeung 4 épék stackable
- Keyboard diakses (arrows, Home/End); setélan klik katuhu dilarapkeun langsung jeung tetep dina klien ayeuna

## Mimiti Gancang

DSH Desktop: Setélan → Plugins → Tambahkeun Plugin, lebetkeun `dsh-codex-effort-slider`, teras lengkep kaluar sareng muka deui DSH.
Windows ZIP: nimba release ZIP ka folder permanén, ngajalankeun `install.cmd`, teras muka deui DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; uji: `npm test` (Node 22+).
Klik katuhu dina slider pikeun setélan; pencét panjang kana touch atanapi Shift + F10 kalayan fokus keyboard ogé dianggo.

## Syarat

DeepSeek Harness (Desktop atawa profil séjén) kalayan modél anu ngarojong usaha alesan; Node.js 22+ pikeun ngembangkeun.

## Catetan

- lengkep kaluar jeung muka deui DSH sanggeus instalasi; slider nembongan dina modél nu ngarojong usaha alesan.
- Repository ieu mangrupa fork / standalone split tina Microqian2th/dsh-codex-effort-slider (MIT).

## Lisénsi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ogé MIT, tingali CONTRIBUTORS.md.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

