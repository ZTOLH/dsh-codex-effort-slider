[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# Curseur d'effort de raisonnement DSH (version autonome style Codex)

Ajoute un curseur d'effort de raisonnement style Codex au menu des modèles de DeepSeek Harness. Pendant le glissement, couleurs, poussière d'étoiles et niveau prévisualisé évoluent ensemble ; seul le niveau affiché est appliqué au relâchement. Clic droit pour personnaliser thèmes, particules et sensation. Version autonome extraite de dsh-think-speed.

## Fonctionnalités principales

- Position, couleur, particules et niveau prévisualisé synchronisés ; validation au relâchement et annulation si le geste est interrompu
- En mode Auto, le glissement reste décoratif et n'écrase pas l'Auto du modèle ; choisir un niveau concret rétablit le réglage manuel
- 4 sensations de glissement, dégradés 3 couleurs, 4 formes de particules et 4 effets cumulables
- Accessible au clavier (flèches, Home/End) ; réglages par clic droit instantanés et persistés

## Démarrage rapide

DSH Desktop : Paramètres → Extensions → Ajouter une extension, saisissez `dsh-codex-effort-slider`, puis quittez et rouvrez DSH.
ZIP Windows : extrayez le ZIP dans un dossier permanent, lancez `install.cmd` puis rouvrez DSH.
CLI : `dsh plugin --profile tui add dsh-codex-effort-slider` ; tests : `npm test` (Node 22+).
Clic droit sur le curseur pour les réglages ; appui long sur tactile ou Maj+F10 au clavier.

## Prérequis

DeepSeek Harness avec un modèle prenant en charge les efforts de raisonnement ; Node.js 22+ pour le développement.

## Notes

- Quittez complètement et rouvrez DSH après installation ; le curseur apparaît pour les modèles compatibles.
- Ce dépôt est un fork / version autonome de Microqian2th/dsh-codex-effort-slider (MIT).

## Licence et crédits

[MIT](LICENSE) ; l'amont Microqian2th/dsh-codex-effort-slider est également MIT, voir CONTRIBUTORS.md.

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](README.md)
