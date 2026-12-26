[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · **Română** · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Glisor de efort de raționament DSH (stil Codex, independent)

Adaugă un glisor de efort de raționament în stil Codex în meniul de modele DeepSeek Harness. Culorile, praful de stele și nivelul previzualizat urmăresc butonul în timpul tragerii, iar la eliberare se aplică doar nivelul afișat. Click dreapta pentru teme, particule și senzație de tragere. Acest depozit conține despărțirea independentă din dsh-think-speed.

## Funcții principale

- Poziția, culorile, particulele și nivelul de previzualizare se actualizează împreună la tragere; confirmare doar la eliberare, cu reversie dacă gestul este anulat
- Când este selectat Auto, tragerea este doar decorativă și nu suprascrie niciodată Auto-ul modelului; alegerea unui nivel concret restabilește controlul manual
- 4 senzații de tragere (rapid/curat/plin/snap moale), degradeuri în 3 culori, 4 forme de particule și 4 efecte supraponabile
- Accesibil din tastatură (săgeți, Home/End); setările din click dreapta se aplică imediat și se păstrează în clientul curent

## Pornire rapidă

DSH Desktop: Setări → Pluginuri → Adaugă plugin, introdu `dsh-codex-effort-slider`, apoi închide complet DSH și redeschide.
Windows ZIP: dezarhivează ZIP-ul din lansare într-un dosar permanent, rulează `install.cmd`, apoi redeschide DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; teste: `npm test` (Node 22+).
Click dreapta pe glisor pentru setări; pe ecran tactil apăsarea lungă sau Shift+F10 cu focus pe tastatură funcționează de asemenea.

## Cerințe de sistem

DeepSeek Harness (Desktop sau alt profil) cu un model care suportă eforturi de raționament; Node.js 22+ pentru dezvoltare.

## Note

- După instalare închide complet DSH și redeschide; glisorul apare la modelele care suportă efort de raționament.
- Acest depozit este un fork / despărțire independentă a Microqian2th/dsh-codex-effort-slider (MIT).

## Licență și credite

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider este de asemenea MIT, vezi CONTRIBUTORS.md.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](README.md)

