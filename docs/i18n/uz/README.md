[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Fikrlash Harakati Surgisi (Codex uslubi, alohida)

DeepSeek Harness model menyusiga Codex uslubidagi fikrlash harakati surgisini qoʻshadi. Sudrashda ranglar, yulduz changi va oldindan koʻrsatilgan daraja tugmachaga ergashadi, qoʻyib yuborilganda faqat koʻrsatilgan daraja qoʻllanadi. Oʻng tugma bilan mavzular, zarralar va sudrash hissini sozlash mumkin. Bu repo dsh-think-speed dan ajratilgan alohida qismdir.

## Asosiy xususiyatlar

- Sudrashda joylashuv, ranglar, zarralar va oldindan koʻrish darajasi birga yangilanadi; faqat qoʻyib yuborilganda tasdiqlanadi, imo-ishora bekor qilinsa ortga qaytariladi
- Auto tanlanganida sudrash faqat bezak boʻlib, modelning Auto sini hech qachon bosib oʻtmaydi; aniq daraja tanlash qoʻlda boshqaruvni qaytaradi
- 4 sudrash hissi (tez/toza/toʻliq/yumshoq snap), 3 rangli gradientlar, 4 zarrachasi shakli va 4 ustma-ust qoʻyiladigan effekt
- Klaviatura bilan ishlash mumkin (strelkalar, Home/End); oʻng tugma sozlamalari darhol qoʻllanadi va joriy mijozda saqlanadi

## Tez boshlash

DSH Desktop: Settings → Plugins → Add Plugin da `dsh-codex-effort-slider` ni kiriting, soʻng DSH ni toʻliq yopib qayta oching.
Windows ZIP: chiqarilgan ZIP ni doimiy papkaga oching, `install.cmd` ni ishga tushiring va DSH ni qayta oching.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testlar: `npm test` (Node 22+).
Sozlamalar uchun surgiga oʻng tugma bosing; sensor ekranda uzoq bosish yoki klaviatura fokusida Shift+F10 ham ishlaydi.

## Tizim talablari

Fikrlash harakatini qoʻllab-quvvatlaydigan modeli bor DeepSeek Harness (Desktop yoki boshqa profil); ishlab chiqish uchun Node.js 22+.

## Izohlar

- Oʻrnatgandan keyin DSH ni toʻliq yopib qayta oching; surgi fikrlash harakatini qoʻllab-quvvatlaydigan modellar ostida koʻrinadi.
- Bu repo Microqian2th/dsh-codex-effort-slider (MIT) ning fork / alohida ajratilgan qismidir.

## Litsenziya va eʼtirof

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ham MIT, CONTRIBUTORS.md ga qarang.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](../../../README.md)

