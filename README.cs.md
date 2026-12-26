[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · **Čeština** · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Posuvník míry uvažování DSH (styl Codex, samostatná verze)

Přidává posuvník míry uvažování ve stylu Codex do nabídky modelů DeepSeek Harness. Barvy, jiskry a náhledovaná úroveň se při tažení pohybují spolu s knoflíkem a po uvolnění se použije pouze zobrazená úroveň. Kliknutím pravým tlačítkem přizpůsobíte motivy, částice a citlivost tažení. Tento repozitář obsahuje samostatné oddělení z dsh-think-speed.

## Hlavní funkce

- Pozice, barvy, částice a náhledová úroveň se aktualizují společně při tažení; potvrzení až po uvolnění, s vrácením při zrušeném gestu
- Je-li zvoleno Auto, tažení je pouze dekorativní a nikdy nepřepíše Auto od modelu; výběr konkrétní úrovně obnoví ruční ovládání
- 4 režimy tažení (rychlý/čistý/plný/jemné zaskočení), 3barevné přechody, 4 tvary částic a 4 skládatelné efekty
- Ovládání klávesnicí (šipky, Home/End); nastavení pravým tlačítkem funguje okamžitě a ukládá se v aktuálním klientovi

## Rychlý start

DSH Desktop: Nastavení → Pluginy → Přidat plugin, zadejte `dsh-codex-effort-slider`, poté DSH úplně ukončete a znovu otevřete.
Windows ZIP: rozbalte ZIP z vydání do trvalé složky, spusťte `install.cmd` a znovu otevřete DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; testy: `npm test` (Node 22+).
Klikněte pravým tlačítkem na posuvník pro nastavení; na dotykové obrazovce dlouhé podržení nebo Shift+F10 s fokusem klávesnice rovněž funguje.

## Systémové požadavky

DeepSeek Harness (Desktop nebo jiný profil) s modelem podporujícím míru uvažování; Node.js 22+ pro vývoj.

## Poznámky

- Po instalaci DSH úplně ukončete a znovu otevřete; posuvník se zobrazí u modelů s podporou míry uvažování.
- Tento repozitář je fork / samostatné oddělení Microqian2th/dsh-codex-effort-slider (MIT).

## Licence a poděkování

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider je rovněž MIT, viz CONTRIBUTORS.md.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](README.md)

