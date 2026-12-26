[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · **Oʻzbekcha** · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider ham MIT, CONTRIBUTORS.md ga qarang.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](README.md)

