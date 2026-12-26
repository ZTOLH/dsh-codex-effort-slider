[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Desliador d'esfòrç de rasonament DSH (independent a l'estil del còdix)

Aumenta un deslizador d'esfòrç de racionament al estil Codex al menú del modèl DeepSeek Harness. Las colors, la polvera estelara e lo nivèl preview seguisson lo boton quand se tira, e solament lo nivèl mostrat es aplicat en liberant. Clicatz amb la dreta per personalizar los tèmas, las particulas e la sensacion de arrassa. Aqueste repo mantén la separacion autonòma de dsh-think-speed.

## Caracteristicas

- La posicion, la color, las particulas e lo nivèl d'aperçu actualizats ensemble pendent lo trach; se realizèron solament al liberament, amb un ròtle en retorn se lo gest es annulat
- Quand Auto es seleccionat, arrèsta es solament decorativa e mai sovent superada per lo modèl-provesit Auto; causir un nivèl de beton restaura lo contraròtle manual
- 4 sensacions de traccion (rapida/purifica/plena/slicada), 3 gradients de colors, 4 formas de particulas e 4 efèctes empachables
- Claviatura accessibla (arrows, Home/End); las configuracions de clic drech s'aplicavan instantaneament e persistisson dins lo client actual

## Començament rapid

DSH Desktop: Ajustaments → Plugins → Ajustar Plugin, inserir `dsh-codex-effort-slider`, puèi quitar e tornar obrir DSH.
Windows ZIP: extrachètz lo ZIP de liberar dins un carregador permanent, executatz `install.cmd`, puèi tornaretz obrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; provesiments: `npm test` (nòde 22+).
Clicatz a drecha sul slider per las configuracions; pressionar longament sus la tòca o Shift+F10 amb accent de teclado tanben fonciona.

## Requèstas

DeepSeek Harness (Desktop o un autre perfil) amb un modèl que sosten los esfòrces de racionalizacion; Node.js 22+ per lo desvolopament.

## Notas

- Totalament descartar e tornar obrir DSH après l'installacion; lo slider apareis jos los modèls que sostenon l'esfòrç de racionalizacion.
- Aqueste repositòri es una division forca / autonòma de Microqian2th/dsh-codex-effort-slider (MIT).

## Licéncia e credits

[MIT](../../../LICENSE); en amont del Microqian2th/dsh-codex-effort-slider es tanben MIT, veire CONTRIBUTORS.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

