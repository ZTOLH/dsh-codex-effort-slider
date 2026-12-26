[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider este de asemenea MIT, vezi CONTRIBUTORS.md.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](../../../README.md)

