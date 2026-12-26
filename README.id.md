[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · **Bahasa Indonesia** · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# DSH Reasoning Effort Slider (Edisi Mandiri Gaya Codex)

Menambahkan slider reasoning effort bergaya Codex ke menu model DeepSeek Harness. Saat digeser, warna, debu bintang, dan level pratinjau mengikuti kenop; hanya level yang ditampilkan yang diterapkan saat dilepas. Klik kanan untuk menyesuaikan tema, partikel, dan sensasi geser. Repo ini memuat pemisahan mandiri dari dsh-think-speed.

## Fitur Utama

- Posisi, warna, partikel, dan level pratinjau berubah bersama saat digeser; hanya komit saat dilepas, dengan rollback bila gerakan dibatalkan
- Saat Auto dipilih, menggeser hanya dekoratif dan tidak pernah menimpa Auto dari model; memilih level konkret mengembalikan kendali manual
- 4 sensasi geser (fast/clean/full/smooth snap), gradien 3 warna, 4 bentuk partikel dan 4 efek yang dapat ditumpuk
- Dapat diakses keyboard (panah, Home/End); pengaturan klik kanan langsung berlaku dan tersimpan di klien saat ini

## Mulai Cepat

DSH Desktop: Settings → Plugins → Add Plugin, masukkan `dsh-codex-effort-slider`, lalu keluar sepenuhnya dan buka ulang DSH.
Windows ZIP: ekstrak ZIP rilis ke folder permanen, jalankan `install.cmd`, lalu buka ulang DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; uji: `npm test` (Node 22+).
Klik kanan slider untuk pengaturan; tekan lama di layar sentuh atau Shift+F10 saat fokus keyboard juga berlaku.

## Persyaratan Sistem

DeepSeek Harness (Desktop atau profil lain) dengan model yang mendukung reasoning effort; Node.js 22+ untuk pengembangan.

## Catatan

- Keluar sepenuhnya dan buka ulang DSH setelah pemasangan; slider muncul pada model yang mendukung reasoning effort.
- Repo ini adalah fork / pemisahan mandiri dari Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](LICENSE); hulu Microqian2th/dsh-codex-effort-slider juga MIT, lihat CONTRIBUTORS.md.

---

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](README.md)

