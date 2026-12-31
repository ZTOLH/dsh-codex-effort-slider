[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Cursor d'esfòrç de rasonament DSH (autonòm d'estil Codex)

Apond un cursor d'esfòrç de rasonament d'estil Codex al menú del modèl DeepSeek Harness. Las colors, la posca estelada e lo nivèl previsualizat seguisson lo boton del temps que l'arrossegatz, e sonque lo nivèl mostrat es aplicat al moment de la sortida. Clicatz amb lo boton drech per personalizar los tèmas, las particulas e la sensacion d'arrossegament. Aqueste repo ten la division autonòma de dsh-think-speed.

## Caracteristicas

- La posicion, la color, las particulas e lo nivèl d'apercebut se meton ensems del temps que s'arrossega; solament engatjat al moment de la sortida, amb un retorn se lo gèst es anullat
- Quand Auto es seleccionat, l'arrossegament es sonque decoratiu e substituís pas jamai l'Auto provesit pel modèl; causir un nivèl de beton restablís lo contraròtle manual
- 4 sensacions d'arrossegament (snap rapid/net/plen/lis), de degradats de 3 colors, 4 formas de particulas e 4 efièches empilables
- Clavièr accessible (flèchas, Acuèlh/Fin); los paramètres del clic drech s'aplican instantanèament e persistan dins lo client actual

## Començament rapid

Burèu DSH: Paramètres → Ensambladors → Apondre un ensamblador, picatz `dsh-codex-effort-slider`, puèi abandonatz completament e tornatz dobrir DSH.
Windows ZIP: extraire lo ZIP de version dins un dorsièr permanent, executar `install.cmd`, puèi tornar dobrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; tèsts: `npm test` (Node 22+).
Clicatz amb lo boton drech sul cursor pels paramètres; una pression longa en tòca o Maj+F10 amb l'enfocament del clavièr fonciona tanben.

## Requèstas

DeepSeek Harness (Burèu o un autre perfil) amb un modèl que pren en carga los esfòrces de rasonament; Node.js 22+ per desvolopament.

## Notas

- Quitar completament e tornar dobrir DSH après l'installacion; lo cursor apareis jos de modèls que prenon en carga l'esfòrç de rasonament.
- Aqueste depaus es una division fork / autonòma de Microqian2th/dsh-codex-effort-slider (MIT).

## Licéncia e credits

[MIT](../../../LICENSE); en amont Microqian2th/dsh-codex-effort-slider es tanben MIT, veire CONTRIBUTORS.md.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

