[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Deslizador de esforzo de razonamento DSH (a forma autónoma do Código)

Engade un deslizador de esforzo de razonamento no estilo Codex ao menú do modelo DeepSeek Harness. As cores, a polvo estelar e o nivel previamente seguen o botón mentres arrastra, e só se aplica o nivel mostrado ao lanzar.

## Características

- A actualización da posición, cor, partículas e nivel de vista previa durante o arrastrado; só se realiza na liberación, con retroceso se o gesto é cancelado
- Cando se selecciona Auto, arrastrar é só decorativo e nunca supera o modelo de Auto; escoller un nivel concreto restaura o control manual
- 4 sensacións de arrasto (rapido/limpo/pleno/smooth snap), gradientes de 3 cores, 4 formas de partículas e 4 efectos empilháveis
- Dispoñible de teclado (arrows, Home/End); as configuracións de clic dereito aplican instantáneamente e persisten no cliente actual

## Comezo rápido

DSH Desktop: Configuracións → Plugins → Adición de Plugin, inserir `dsh-codex-effort-slider`, entón deixar completamente e reabrir DSH.
Windows ZIP: extraer o ZIP de liberación para unha carpeta permanente, executar `install.cmd`, e despois reabrir DSH.
CLI: `dsh plugin --profile tui add dsh-codex-effort-slider`; probas: `npm test` (nodo 22+).
Fai clic dereito no deslizador para as configuracións; pulsación longa en toque ou Shift+F10 con teclado foco tamén funciona.

## Requisitos

DeepSeek Harness (Desktop ou outro perfil) con un modelo que apoie os esforzos de razoamento; Node.js 22+ para desenvolvemento.

## Notas

- Deixar completamente e reabrir DSH despois da instalación; o deslizador aparece baixo modelos que apoian o esforzo de razoamento.
- Este repositorio é unha división fork / standalone de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); a montante Microqian2th/dsh-codex-effort-slider é tamén MIT, ver CONTRIBUTORS.md.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

