[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · **Bahasa Melayu** · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider juga MIT, lihat CONTRIBUTORS.md.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](README.md)

