[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# DSH Reasoning Effort Slider (Codex-style standalone)

Afegeix un deslizador d'esforç de raonament d'estil Codex al menú del model DeepSeek Harness. Els colors, la pols estel·lar i el nivell previsualitzat segueixen el botó a mesura que arrastreu, i només s'aplica el nivell mostrat en l'alliberament.

## Característiques

- La posició, el color, les partícules i el nivell de vista prèvia s'actualitzen al mateix temps mentre es arrossega; només es comprometen en l'alliberament, amb reversió si es cancel·la el gest
- Quan s'ha seleccionat Automàtic, l'arrossegament és només decoratiu i mai substitueix el model proporcionat automàtic; triar un nivell concret restableix el control manual
- 4 sensacions de resistència (rapid/clean/full/smooth snap), gradients de 3 colors, 4 formes de partícules i 4 efectes apilables
- Accés al teclat (fleches, Home/End); les configuracions de clic dret s'apliquen immediatament i persisteixen en el client actual

## Un començament ràpid

Desktop de DSH: Configuracions → Plugins → Afegir Plugin, introdueix `dsh-codex-effort-slider`, després abandona completament i torna a obrir DSH.
Windows ZIP: extraure el ZIP de llançament a una carpeta permanent, executar `install.cmd` i després tornar a obrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; proves: `npm test` (Node 22+).
Feu clic amb el botó dret del deslligador per a la configuració; també funciona premint durant molt de temps al tacte o Shift+F10 amb focus en el teclat.

## Requisits

DeepSeek Harness (Desktop o un altre perfil) amb un model que suporta esforços de raonament; Node.js 22+ per al desenvolupament.

## Notes

- Acabar completament i reobrir DSH després de la instal·lació; el control deslizant apareix sota els models que donen suport a l'esforç de raonament.
- Aquest repositori és una divisió de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); a la part superior Microqian2th/dsh-codex-effort-slider també és MIT, vegi CONTRIBUTORS.md.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

