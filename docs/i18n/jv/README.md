[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Slider Usaha Penalaran DSH (gaya Codex)

Menambahkan slider usaha penalaran gaya Codex ke menu model DeepSeek Harness. Warna, bintang, dan tingkat pratinjau mengikuti pengaturan saat ditarik, dan hanya tingkat yang ditampilkan yang diaplikasikan saat rilis. Klik kanan untuk menyesuaikan tema, partikel, dan sensasi drag. Repo ini memuat bagian independen dari dsh-think-speed.

## Fitur

- Posisi, warna, partikel, dan tingkat pratinjau diperbarui bersama saat sedang ditarik; hanya disimpan saat rilis, dengan pembatalan jika gerakan dibatalkan.
- Saat "Auto" dipilih, penggeser hanya berfungsi sebagai hiasan dan tidak akan menggantikan Auto yang disediakan oleh model; memilih tingkat konkret kembali memberikan kontrol manual.
- 4 jenis sensasi drag (cepat/bersih/penuh/tangkapan halus), 3 gradasi warna, 4 bentuk partikel, dan 4 efek yang bisa diduplikasi.
- Akses melalui keyboard (panah, Home/End); pengaturan dengan klik kanan berlaku langsung dan bertahan di klien saat ini.

## Wiwit cepet

DSH Desktop: Settings → Plugins → Add Plugin, masukkan `dsh-codex-effort-slider`, lalu keluarkan dan buka kembali DSH secara penuh.
Windows ZIP: ekstrak ZIP rilis ke folder permanen, jalankan `install.cmd`, lalu buka kembali DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; pengujian: `npm test` (Node 22+).
Klik kanan ing slider kanggo pengaturan; nggawe tekan panjang ing touch aja, ana panyebut Shift+F10 karo fokus keyboard.

## Syarat

DeepSeek Harness (Desktop aja profile) karo model sing menehi pengalaman penalaran; Node.js 22+ kanggo pengembangan.

## Cathetan

- Ngangkangi lan mbuka DSH kembali setel; slider muncul ing model sing menehi pengalaman penalaran.
- Repository iki yaiku fork / pembagian mandiri saka Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider uga MIT, lihat CONTRIBUTORS.md.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

