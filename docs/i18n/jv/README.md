[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Nambahake slider upaya penalaran gaya Codex menyang menu model DeepSeek Harness. Werna, bledug lintang lan level pratinjau ngetutake tombol nalika sampeyan nyeret, lan mung level sing ditampilake ditrapake nalika dirilis. Klik tengen kanggo ngatur tema, partikel lan rasane seret. Repo iki nyekel pamisah mandhiri saka dsh-think-speed.

## Fitur

- Posisi, werna, partikel lan tingkat pratayang nganyari bebarengan nalika nyeret; mung dijaluk nalika ngeculake, kanthi rollback yen gerakan dibatalake
- Nalika Auto dipilih, nyeret mung dekoratif lan ora nate ngilangi model sing diwenehake kanthi otomatis; milih level konkrit mulihake kontrol manual
- 4 rasa nyeret (cepet / resik / kebak / lancar), 3 warna gradien, 4 bentuk partikel lan 4 efek sing bisa ditumpuk
- Keyboard diakses (arrow, Home / End); setelan klik tengen ditrapake langsung lan tetep ing klien saiki

## Wiwit cepet

Desktop DSH: Setelan → Plugin → Tambah Plugin, ketik `dsh-codex-effort-slider`, banjur rampung metu lan mbukak maneh DSH.
Windows ZIP: extract the release ZIP to a permanent folder, run `install.cmd`, banjur mbukak maneh DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tes: `npm test` (Node 22+).
Klik-tengen ing slider kanggo setelan; tekan dawa ing tutul utawa Shift + F10 kanthi fokus keyboard uga bisa digunakake.

## Syarat

DeepSeek Harness (Desktop utawa profil liyane) kanthi model sing ndhukung upaya penalaran; Node.js 22+ kanggo pangembangan.

## Cathetan

- Mandheg lan mbukak maneh DSH sawise instalasi; geser katon ing model sing ndhukung upaya penalaran.
- Repository iki minangka fork / pamisah mandiri saka Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider uga MIT, waca CONTRIBUTORS.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

