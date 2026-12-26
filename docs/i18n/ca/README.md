[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Esticula de l'esforç de racionalització DSH (autònoma a l'estil del codi)

A més, el sistema de control d'estrenació de la seva configuració és un sistema que permet a l'usuari utilitzar una pantalla de control de la seva manera de pensar.

## Característiques

- La posició, color, partícules i nivell d'anàlisi actualitzen junts durant el tir; només es comprometen en la liberació, amb retrocessió si el gest és cancel·lat
- Quan s'elegeix Auto, arrastar és només decoratiu i mai supera l'Auto proporcionat pel model; escollir un nivell de concret restaureix el control manual
- 4 sensacions de resistència (rapide/limpa/plega/slanca), gradients de 3 colors, 4 formes de partícules i 4 efectes empilables
- Tastàfon accessible (arrows, Home/End); les configuracions de clic dret s'apliquen instantàniament i persisten en el client actual

## Un començament ràpid

DSH Desktop: Configuracions → Plugins → Add Plugin, introduir `dsh-codex-effort-slider`, després deixar completament i tornar a obrir DSH.
Windows ZIP: extraure el ZIP de sortida a una carpeta permanent, executar `install.cmd`, després tornar a obrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; proves: `npm test` (node 22+).
Clica amb el botó dret en el deslizador per a les configuracions; premeu llarg sobre el toc o Shift+F10 amb enfocament del teclat també funciona.

## Requisits

DeepSeek Harness (Desktop o un altre perfil) amb un model que dóna suport als esforços de racionalització; Node.js 22+ per al desenvolupament.

## Notes

- Deixar i tornar a obrir DSH completament després de la instal·lació; el slider apareix sota els models que donen suport al esforç de racionalització.
- Aquest repositori és una divisió forca / independent del Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); en ascens Microqian2th/dsh-codex-effort-slider també és MIT, veure CONTRIBUTORS.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

