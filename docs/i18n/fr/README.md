[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · **Français** · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) ; l'amont Microqian2th/dsh-codex-effort-slider est également MIT, voir CONTRIBUTORS.md.

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](../../../README.md)
