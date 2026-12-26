[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Pelaras Usaha Penalaran DSH (gaya Codex, berasingan)

Menambah pelaras usaha penalaran gaya Codex pada menu model DeepSeek Harness. Warna, debu bintang dan tahap pratonton mengikuti tombol semasa diseret, dan pada pelepasan hanya tahap yang dipaparkan digunakan. Klik kanan untuk menyesuaikan tema, zarah dan rasa seretan. Repo ini mengandungi pisahan berasingan daripada dsh-think-speed.

## Ciri Utama

- Kedudukan, warna, zarah dan tahap pratonton dikemas kini bersama semasa diseret; disahkan hanya pada pelepasan, dengan undur jika gerakan dibatalkan
- Apabila Auto dipilih, seretan hanya hiasan dan tidak pernah menimpa Auto daripada model; memilih tahap tertentu memulihkan kawalan manual
- 4 rasa seretan (pantas/bersih/penuh/snap lembut), kecerunan 3 warna, 4 bentuk zarah dan 4 kesan boleh timpa
- Boleh diakses papan kekunci (anak panah, Home/End); tetapan klik kanan berkuat kuasa serta-merta dan kekal dalam klien semasa

## Mula Pantas

DSH Desktop: Tetapan → Pemalam → Tambah Pemalam, masukkan `dsh-codex-effort-slider`, then tutup DSH sepenuhnya dan buka semula.
Windows ZIP: ekstrak ZIP keluaran ke folder kekal, jalankan `install.cmd`, then buka semula DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; ujian: `npm test` (Node 22+).
Klik kanan pada pelaras untuk tetapan; pada skrin sentuh tekan lama atau Shift+F10 dengan fokus papan kekunci juga berfungsi.

## Keperluan Sistem

DeepSeek Harness (Desktop atau profil lain) dengan model yang menyokong usaha penalaran; Node.js 22+ untuk pembangunan.

## Nota

- Tutup DSH sepenuhnya dan buka semula selepas pemasangan; pelaras muncul pada model yang menyokong usaha penalaran.
- Repo ini ialah fork / pisahan berasingan Microqian2th/dsh-codex-effort-slider (MIT).

## Lesen & Penghargaan

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider juga MIT, lihat CONTRIBUTORS.md.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](../../../README.md)

